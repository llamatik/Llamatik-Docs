---
title: "Open models from Hugging Face"
weight: 19
---

The Llamatik app handles `llamatik://open_from_hf` links. This is what **Use this model → Llamatik** on a Hugging Face model page sends. The link opens the app, which shows the model for review. You download it only when you confirm, and then you can run it locally.

> **Status.** The link handling is implemented for Android, iOS, macOS, Windows and Linux. The `llamatik://` form has been run on **Android** and the **desktop** app. The **HTTPS form is not verified on a device yet**: it needs the signing fingerprints published on the website and a deployed site. The iOS code has not been built or run, and Windows and Linux registration is covered by unit tests only. See [Platforms](#platforms).

## Link format

```text
https://www.llamatik.com/open_from_hf?model=<owner/repository>[&file=<path inside the repository>]
```

This is the address Hugging Face sends. On **Android and iOS** the system opens the app for it once the domain is verified. Everywhere else, and when the app is not installed, it opens a web page that shows the model and offers **Open in Llamatik** and a download link. The same request also works through the app's own address, `llamatik://open_from_hf?model=...`, which the web page uses.

| Parameter | Required | Meaning |
|---|---|---|
| `model` | yes | Hugging Face repository id, `owner/name` |
| `file` | no | A `.gguf` file in that repository. A path such as `Q4_K_M/model.gguf` is allowed. |

```text
https://www.llamatik.com/open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF
https://www.llamatik.com/open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF&file=qwen2.5-0.5b-instruct-q4_k_m.gguf
https://www.llamatik.com/open_from_hf?model=unsloth%2FQwen3-4B-Instruct-2507-GGUF&file=Qwen3-4B-Instruct-2507-Q4_K_M.gguf
llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF
```

Parameters are URL-decoded.

### What the app accepts

A link comes from outside the app, so it is treated as untrusted. It is accepted only if all of this holds. Otherwise the app says the link is not valid and does nothing.

- The address is `https://www.llamatik.com/open_from_hf` (the exact host, no port or user name, the exact path; `llamatik.com` without `www` is not accepted) or `llamatik://open_from_hf`. The only parameters are `model` and `file`, each at most once.
- `model` looks like a repository id: `owner/name` with letters, digits, `.`, `_` and `-`.
- `file`, when present, is a relative path of safe characters that ends in `.gguf`. It has no `..`, no leading or doubled `/`, no `\` and no `:`.
- The link is at most 2,048 characters and has no control characters.

**The link never carries a download address.** Llamatik reads the repository from Hugging Face's public API. The file must be one the repository itself lists. The download address is built from the repository id and that path.

## What happens

1. The system opens Llamatik, or hands the link to the running app. A link that arrives while the app is still starting is kept until the screen is ready. The same link twice in a row counts once.
2. Llamatik reads the repository with no account and no token: its details, the first paragraph of the model card, and the list of files.
3. The **Import from Hugging Face** screen shows the repository, description, license, architecture, size, the file and whether it should fit this device. If the link names no file, the GGUF files (quantizations) are listed and the one that suits the device is selected.
4. **Nothing is downloaded until you press Download model.** The download uses the same downloader as the rest of the app (resume, retries, split files).
5. The download belongs to the app, not to the screen. It carries on if you close the screen, shows its progress in the models list like any other download, and opening the same link again shows it. **Cancel** stops it and adds nothing.
6. When it finishes, the screen offers **Load model** or **Close**. The model is in your list either way, and it is only loaded if you choose to.

A model that is already installed shows **Open existing model** instead of a download button. A model that is in your list but not downloaded is downloaded under its existing entry, not added twice.

### What is not imported

Each of these gets a clear message:

- repositories with no GGUF files
- vision projectors (`mmproj-*`) and importance matrices
- split models with a missing part
- gated repositories, which need an account and an accepted agreement, and private repositories
- image, video and speech models, for now. The check is in one place (`categoryFor`), so adding them later is a small change.

Embedding models import as embedding models.

## Platforms

| Platform | How the link arrives | Verified |
|---|---|---|
| Android | Verified App Link for the https address (`autoVerify`), plus the `llamatik://` scheme | `llamatik://` works on a device. The App Link needs `assetlinks.json` with the signing fingerprints. |
| iOS | Universal Link (`applinks:www.llamatik.com`), plus the `llamatik://` scheme | Kotlin compiles. Not built or run. Needs the Associated Domains capability, the deployed file and a signed build. |
| macOS | The web page, then `llamatik://` | The built bundle was checked. **Universal Links are not supported**: the desktop package has no Developer ID signing or provisioning profile. |
| Windows | The web page, then `llamatik://`, which the installed app registers for the current user on first run | Unit-tested with a fake `reg`. Not run on Windows. |
| Linux | The web page, then `llamatik://`, which the installed app registers on first run | Unit-tested with a fake `xdg-mime`. Not run on Linux. |
| Web app | Not supported. A browser page cannot register a link scheme. | n/a |

The packages made by jpackage (`.msi`, `.deb`) cannot register a URL scheme at install time. That is why the installed app does it for the current user the first time it runs, and again if it moved. A development run from Gradle registers nothing.

### The web page

`https://www.llamatik.com/open_from_hf` is a static page in 12 languages. It reads `model` and `file` in the browser, applies the same rules as the app, and shows the repository and file as plain text. **Open in Llamatik** is a normal link to the `llamatik://` address: the page never opens it by itself and never redirects. It also links back to the model on Hugging Face and to the downloads, keeping `model` and `file`. It has no analytics or third-party scripts and sends nothing anywhere.

### Domain verification

The system opens the app for the https address only after it has checked a file on the website:

- Android reads `https://www.llamatik.com/.well-known/assetlinks.json`, which must list the package `com.llamatik.app.android` and the SHA-256 fingerprint of every certificate that signs an installed build (Play App Signing key, upload key, and a debug key for testing). The fingerprints are not in the repository, so the file is empty until they are added.
- iOS reads `https://www.llamatik.com/.well-known/apple-app-site-association`, which lists the Team ID and bundle id and only the path `/open_from_hf`. The app needs the Associated Domains capability.

Both files must be served without a redirect or a login. Check them on the live site with `adb shell pm get-app-links com.llamatik.app.android` (Android 12 and later) and `curl -s https://app-site-association.cdn-apple.com/a/v1/www.llamatik.com` (Apple). Opening the link with `adb shell am start` proves nothing about verification.

### One running copy on desktop

On Windows and Linux a link starts a new process. If Llamatik is already running, that process hands the link over and exits, so a link never opens a second copy of the app with a second model in memory. It uses an exclusive lock on `~/.llamatik/instance.lock`, released by the system when the process ends, and a small file in `~/.llamatik/links/`, which the running app reads and deletes. A link that is not collected within two minutes is dropped. Starting the app yourself, with no link, is unchanged.

## Try it

Any public GGUF repository works. This one is small (about 490 MB for the Q4_K_M file):

```text
https://www.llamatik.com/open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF&file=qwen2.5-0.5b-instruct-q4_k_m.gguf
llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF&file=qwen2.5-0.5b-instruct-q4_k_m.gguf
```

Android, with a device or emulator:

```bash
adb shell am start -a android.intent.action.VIEW \
  -d "llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF"
```

Try it with the app closed, in the background and open on another screen. Keep the quotes, because `&` would otherwise end the command.

```bash
# iOS Simulator
xcrun simctl openurl booted "llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF"

# macOS, with the packaged app
open "llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF"

# Linux
xdg-open "llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF"
```

```powershell
# Windows
Start-Process "llamatik://open_from_hf?model=Qwen/Qwen2.5-0.5B-Instruct-GGUF"
```

To check the refusals, try `&file=model.bin` (not a `.gguf`) and `model=nobody/does-not-exist` (not found).

## For model publishers

This is the entry for Hugging Face's Local Apps list. It follows the format Hugging Face uses for other local apps. It lives in Hugging Face's repository, not in Llamatik's.

```typescript
llamatik: {
    prettyLabel: "Llamatik",
    docsUrl: "https://www.llamatik.com",
    mainTask: "text-generation",
    displayOnModelPage: isLlamaCppGgufModel,
    deeplink: (model, filepath) => {
        const url = new URL("https://www.llamatik.com/open_from_hf");
        url.searchParams.set("model", model.id);
        if (filepath) url.searchParams.set("file", filepath);
        return url;
    },
},
```

The Llamatik side follows this contract. The app has not been run on iOS yet, so check that before submitting the entry.

## Limits

- Only GGUF text and embedding models are imported.
- The file list is read page by page, up to 10 pages.
- The model card's first paragraph is a best effort. A repository with no readable card just has no description.
- `llamatik:` without `//` is rejected, because parsing is strict. Android, iOS and browsers always send `//`.
- The https form only works on Android and iOS after domain verification. Elsewhere it opens the web page.
