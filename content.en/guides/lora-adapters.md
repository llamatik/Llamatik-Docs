---
title: "LoRA adapters"
weight: 12
---

A LoRA adapter is a small file (typically tens of MB) that changes how a base model behaves, without shipping a second full copy of the model.
Train one with a tool such as [Unsloth](https://github.com/unslothai/unsloth), convert it to GGUF, and apply it at runtime.

Llamatik runs adapters. It does not train them.

## Adapter or merged model?

There are two ways to ship a fine-tune. Pick one.

| | **LoRA adapter** | **Merged GGUF** |
|---|---|---|
| What you ship | Base model + a small adapter file | One full model file (GBs) |
| Several variants of one base | Ship the base once, swap adapters at runtime | One full download per variant |
| Switch at runtime | Yes | No, reload the model |
| Simplicity | Needs a matching base model | Works with `initGenerateModel` alone |
| Platforms | Android, iOS, Desktop, WASM | All |

## 1. Fine-tune with Unsloth

Follow Unsloth's notebooks for your base model. When training finishes you have a LoRA adapter: a directory with `adapter_model.safetensors` and `adapter_config.json`.

{{< hint warning >}}
Use the **same base model**, same architecture and size, on-device as the one you trained on. An adapter only works with the model it was trained for.
{{< /hint >}}

## 2. Export to GGUF

Convert the adapter with the script that ships with llama.cpp:

```bash
python llama.cpp/convert_lora_to_gguf.py ./lora_dir \
    --base ./path/to/base-model-hf \
    --outfile my-adapter.gguf
```

You also need the **base model as GGUF**: the model's official GGUF release, or `convert_hf_to_gguf.py`.

To ship a merged model instead, Unsloth can export one directly. Load the result like any other model, with no extra API:

```python
model.save_pretrained_gguf("my-model", tokenizer, quantization_method="q4_k_m")
```

{{< hint info >}}
Check these commands against the Unsloth and llama.cpp docs, because both tools change often.
A LoRA applied on top of a heavily quantised base can lose some of the fine-tune's quality. If results look weak, try a higher-precision base (Q8_0 or F16).
{{< /hint >}}

## 3. Use the adapter in Llamatik

```kotlin
// 1. Load the base model as usual
LlamaBridge.initGenerateModel(LlamaBridge.getModelPath("base-model-Q8_0.gguf"))

// 2. Attach the adapter. Returns a handle (>= 1), or -1 on failure
val handle = LlamaBridge.loadLoraAdapter(
    LlamaBridge.getModelPath("my-adapter.gguf"),
    scale = 1.0f
)
check(handle >= 0) { "Adapter did not load: wrong base model or not a LoRA GGUF?" }

// 3. Generate as normal. The adapter is active everywhere, including LlamaSession
val reply = LlamaBridge.generate("Hello!")

// 4. Blend, or switch off without reloading from disk
LlamaBridge.setLoraAdapterScale(handle, 0.5f)
LlamaBridge.setLoraAdapterScale(handle, 0f)   // plain base model
LlamaBridge.setLoraAdapterScale(handle, 1f)   // fine-tuned again

// 5. Remove
LlamaBridge.unloadLoraAdapter(handle)
LlamaBridge.clearLoraAdapters()               // or drop all at once
```

## Behaviour to know about

- **Call it after `initGenerateModel()`.** Loading a new model, or calling `shutdown()`, drops all adapters. Load them again afterwards.
- **Stacking.** You can load several adapters at once, each with its own scale.
- **Scale.** `1.0` is the strength the adapter was trained at. Lower values blend towards the base model, and `0` disables the adapter.
- **KV cache is cleared on every change.** Loading, rescaling or unloading an adapter clears the cache of the global context and of every [`LlamaSession`]({{< relref "/api/llamasession" >}}), because it was computed with the previous weights. The next turn re-reads the history.
- **It waits for running generations.** A change cancels in-flight generations and applies once they stop.
- **MTP.** Adapters apply to the main model, not to the [MTP]({{< relref "/guides/multi-token-prediction" >}}) draft head. Output is still verified by the adapted model, so it stays correct.
- **Failure returns `-1`.** Typical causes: no model loaded, the file is missing or is not a LoRA GGUF, or the adapter was trained for a different base model.

## Platform notes

| Platform | LoRA support |
|---|---|
| Android | Yes |
| iOS | Yes |
| JVM / Desktop | Yes |
| WASM | Yes, with differences (see below) |

## In the Llamatik app

Open **Models**, then **LoRA adapters**. Add an adapter with the **+** button (download from a URL) or the folder button (pick a `.gguf` file; not available on web), then tap it to switch it on for the loaded text model. You can switch several on at once, and tap again to switch one off.

- Load a text model first. An adapter needs one to apply to.
- Adapters you switch on are remembered and applied again every time the text model loads.
- If an adapter does not load, it was most likely made for a different base model.

## WASM (web)

On the web the work runs in a worker, so:

- `loadLoraAdapter()` returns a handle at once, and a failed load only shows up later: the handle stops working, so `setLoraAdapterScale()` and `unloadLoraAdapter()` return `false` for it.
- The path is an IndexedDB key, not a file path. Download the adapter first, like a model.
- The `llamatik_wasm` engine must be built with the LoRA exports. Rebuild it if the worker says the build does not support LoRA adapters.
- Changes are refused while a reply is being generated.

## Suggested pipeline

```
Unsloth (GPU) -> LoRA adapter -> convert_lora_to_gguf.py -> my-adapter.gguf --+
                                                                              +--> Llamatik (phone / desktop)
base model GGUF (official release or convert_hf_to_gguf.py) -----------------+
```
