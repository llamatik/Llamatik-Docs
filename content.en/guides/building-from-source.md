---
title: "Building from source"
weight: 12
---

The pre-built Maven Central artifacts include CPU-only native binaries everywhere except macOS, where Metal is enabled by default. If you need a GPU backend such as Vulkan or CUDA you must build Llamatik from source and pass the appropriate CMake flags.

## Extra CMake flags

The `llamatik.cmake.args` Gradle property (or the `LLAMATIK_CMAKE_ARGS` environment variable as a fallback) lets you append flags to the CMake configure step without editing the build script.

Values are split on whitespace. Flags containing spaces are not supported.

### Vulkan (Android / Desktop Linux)

```bash
./gradlew :library:build -Pllamatik.cmake.args="-DGGML_VULKAN=ON"
```

### CUDA (Desktop Linux / Windows)

```bash
./gradlew :library:build -Pllamatik.cmake.args="-DGGML_CUDA=ON"
```

### Using the environment variable

```bash
LLAMATIK_CMAKE_ARGS="-DGGML_VULKAN=ON" ./gradlew :library:build
```

### Multiple flags

```bash
./gradlew :library:build -Pllamatik.cmake.args="-DGGML_VULKAN=ON -DGGML_VULKAN_VALIDATE=ON"
```

## Scope

The extra flags are forwarded to these targets:

| Target | Receives flags |
|---|---|
| Apple wrapper (macOS / iOS simulator / iOS device) | Yes |
| Desktop JNI (macOS, Linux, Windows) | Yes |
| Android (`externalNativeBuild`) | Yes |
| WASM / Emscripten | **No** — GPU backends do not apply to WebAssembly |

## The WASM engine

The browser engine (`llamatik_wasm.mjs` and `llamatik_wasm.wasm`) is built from `core/cmake/llamatik-wasm` with Emscripten and is **not stored in the repository**. It is a build output and is git-ignored.

- `./gradlew :core:copyLlamatikWasmToResources` builds it and copies it into the `core` resources.
- Building the web app (`:composeApp:wasmJsBrowserDistribution`, or any task that processes the `wasmJs` resources) builds it if needed and copies it into `composeApp`, together with `llamatik_worker.mjs`.
- `llamatik_worker.mjs` is source and lives in `core`. The app copies it on every build, so the worker always matches the engine; do not edit the copy in `composeApp`.
- You need an Emscripten SDK on the path (or configured for Gradle). The engine, the worker and the Kotlin bridge are a matched set: a worker newer than the engine falls back to the old blocking exports, and an older worker cannot use a new engine's features.

## iOS limitation

The `mergeLlamaStatic*` step that produces the iOS fat static library merges a hardcoded list of ggml archives. If a GPU backend produces additional archives (for example a Vulkan MoltenVK layer), they will **not** be included in the merged binary. A build warning is emitted when extra flags are passed to an iOS target as a reminder. Desktop and Android GPU builds are not affected.

## Excluding Whisper and Stable Diffusion

`whisper.cpp` (speech-to-text) and `stable-diffusion.cpp` (image and video generation) are the two largest native dependencies. If you only need text generation, embeddings or vision, you can build Llamatik without either of them to get a smaller binary.

Both are **included by default**. Turn them off with these Gradle properties:

| Gradle property | Environment variable | Default | Excludes |
|---|---|---|---|
| `llamatik.whisper` | `LLAMATIK_WHISPER` | `true` | whisper.cpp ([`WhisperBridge`]({{< ref "api/whisperbridge" >}})) |
| `llamatik.stableDiffusion` | `LLAMATIK_STABLE_DIFFUSION` | `true` | stable-diffusion.cpp ([`StableDiffusionBridge`]({{< ref "api/stablediffusionbridge" >}}), video generation and the video upscaler) |

```bash
# Without Whisper
./gradlew :core:assembleRelease -Pllamatik.whisper=false

# Without Stable Diffusion
./gradlew :core:assembleRelease -Pllamatik.stableDiffusion=false

# Without either (LLM, embeddings and vision only)
./gradlew :core:assembleRelease -Pllamatik.whisper=false -Pllamatik.stableDiffusion=false

# Using environment variables
LLAMATIK_WHISPER=false LLAMATIK_STABLE_DIFFUSION=false ./gradlew :core:jvmJar
```

The switches are forwarded to every native build as the CMake options `LLAMATIK_WHISPER` and `LLAMATIK_STABLE_DIFFUSION`, so they work for Android, desktop JNI, the iOS/macOS wrapper and WASM. The WASM build already skipped either library when its source folder was missing; the flags now let you skip it explicitly. Any value other than `false` keeps the library enabled.

### What happens when a component is excluded

The Kotlin API is unchanged, so your code still compiles. Calling an excluded feature fails at runtime:

| Platform | Behaviour |
|---|---|
| Android, Desktop (JVM) | The native library loads normally. Calling a Whisper or Stable Diffusion function throws `UnsatisfiedLinkError`, because those JNI symbols are not present. |
| iOS | A small stub is compiled in place of the library. `initModel` returns `false` and generation or transcription returns an empty result. |
| WASM | The corresponding exports are not built. |

Guard calls to these features (for example behind a `try/catch` or your own feature flag) if the same code runs against both full and reduced builds.

> **Note:** After changing these flags, run a clean build (`./gradlew :core:clean`) so no previously built Whisper or Stable Diffusion archives are picked up, particularly for iOS where the merge step reuses libraries already present in the build folder.

## Enabling GPU layers at runtime

Once you have built with a GPU backend enabled, set `gpuLayers` in `GenerateParams` to offload computation:

```kotlin
LlamaBridge.updateGenerateParams(
    gpuLayers = -1  // offload all layers
)
```

See [Generation parameters]({{< ref "guides/generation-parameters" >}}) for the full `gpuLayers` reference.
