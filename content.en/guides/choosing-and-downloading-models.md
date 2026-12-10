---
title: "Choosing and downloading models"
weight: 14
---

How the Llamatik app picks, lists and downloads models. It also explains the choices behind them, which are useful when you build the same thing in your own app. For picking a model by quantization and size in general, see [Models](../../getting-started/models/).

## The first download is chosen for your device

On a fresh install, the app offers the best model that suits the device instead of one fixed model. It reads the device (`DeviceInfo`) and chooses from a fixed list (`ModelChooser`).

**What it reads**

| Platform | Memory | Free disk |
|---|---|---|
| Android | `/proc/meminfo` | `StatFs` |
| iOS | `NSProcessInfo` | not read |
| Desktop | the JVM's memory bean. Apple Silicon is recognised as unified memory. | read |
| Browser | `navigator.deviceMemory`, which is coarse, so it is kept modest | not read |

**What fits.** A model fits when its file size + 10% + 0.5 GB is within a share of the memory. This is the same estimate that canirun.ai uses.

| Device | Share of memory |
|---|---|
| Phone | about a third |
| Desktop | half |
| CPU and GPU share memory (Apple Silicon) | 60% |
| Browser | at most 2.5 GB |

The file must also fit the free disk with 20% to spare.

**What is considered.** Only models that can run the agent (rated *recommended* or *basic*, see below) and that may be used commercially. Among those that fit, the better agent rating wins, then the larger size. If nothing fits, the smallest candidate is offered and flagged.

Examples: a 4 GB phone gets Gemma 3 1B, an 8 GB phone Qwen 2.5 1.5B, a 12 GB phone Qwen 3 4B. A 16 GB Apple Silicon Mac gets Qwen 2.5 7B, a 32 GB one the 14B, a 64 GB one the 30B A3B. Existing installs are not changed.

**Speed is not estimated.** That would need a table of GPU memory bandwidth, as canirun.ai keeps. A model that is too slow on your device has to be replaced from the Models screen.

**Hugging Face confirms the choice.** Before the download, the app asks Hugging Face's public API, with no account, whether every file still exists, is not gated, and what its real size is. A renamed, deleted or gated file is skipped for the next best fit. Offline or on any error, the catalog's own details are used. The catalog is a vetted list, and the API only confirms and refreshes it. An open search of Hugging Face is not used for the default, because a search for "instruct" returned vision models, coder models and reasoning fine-tunes that would break the agent or have unclear licenses.

In the Models list, the model the chooser would pick for this device has a **Recommended for this device** chip. Sizes over 1,000 MB are shown in GB.

## Which models suit the agent

The agent needs a model that answers in a strict JSON format. Gemma 3 1B often leaves it: it leaks plans, writes calls as text, or mixes narration with JSON. Qwen 3 would be worse today, because it starts with a reasoning block the agent cannot read.

Each catalog model shows a chip:

| Chip | Meaning |
|---|---|
| **Agent: recommended** | Follows the tool format reliably |
| **Agent: basic** | Works, with more mistakes. The two Qwen 2.5 1.5B models and Gemma 3 1B are here. |
| **Not for agent** | Every Q2 model, Qwen 3 (reasoning block), Gemma 3 270M and SmolVLM |

Imported and custom models show no chip, because the app cannot know. The ratings are a judgment from general knowledge and from testing with Gemma. They are not a benchmark.

**Models added for the agent** (appended after the existing ones, so a startup model does not change):

| Model | Size |
|---|---|
| Qwen 2.5 1.5B Instruct Q4 KM | 1,117 MB |
| Qwen 2.5 1.5B Instruct Q8_0 | 1,895 MB |
| Qwen 3 4B Instruct 2507 Q4 KM | 2,497 MB |
| Qwen 2.5 7B Instruct Q4 KM | 4,683 MB (2 files) |
| Qwen 2.5 14B Instruct Q4 KM | 8,988 MB (3 files) |
| Qwen 3 30B A3B Instruct 2507 Q4 KM | 18,557 MB |

They answer directly, with no reasoning block, and were trained for tool calling and JSON output. All are Apache-2.0 and ungated, checked against the Hugging Face API.

**License.** Qwen 2.5 3B was removed from the catalog because it is under the Qwen Research License, which restricts commercial use. A copy someone already downloaded stays on disk, but it no longer appears in the list, and the app does not delete it. A model with a restricted license shows a **Non-commercial license** chip, and the chooser never picks one, including imported or future entries.

## The model you chose is remembered

The app used to load the first downloaded model in catalog order at every start. A Qwen model you chose was replaced by Gemma after each restart. Now the last loaded generation model is saved and loaded first. The catalog order only applies when there is none, or when it was deleted.

## Downloads resume

A long transfer often loses its connection part way, with an error such as `BUFFER_UNDERFLOW with EOF`, and the downloader used to throw away everything. It now repeats the request with a `Range` header for the missing part.

- Up to 6 attempts, with a growing pause between them.
- If the server ignores the range and sends the whole file, it starts again from zero.
- A connection that ends early without an error is detected from the content length.
- A 4xx answer is not retried. A 5xx is.
- The same code runs on every platform, including the browser.

If all attempts fail, or the app is closed, the partial file is deleted and the next try starts from zero.

## Models made of several files (split GGUF)

Large models are published as `name-00001-of-00003.gguf`, `name-00002-of-00003.gguf` and so on. The engine loads the first file and finds the others next to it by name, so the app downloads and stores them together.

- All the files go into a folder of their own under their original names. The saved path is the first file.
- A model counts as downloaded only when every file is there.
- Deleting it removes every file, including partly downloaded ones, and the folder.
- Each file carries on from what an earlier run left, so an interrupted or cancelled download is not lost. A finished file costs one request, answered with 416.
- It works in the common download path (desktop, iOS), in the Android background worker, and in the first-run download.
- A browser cannot keep several files together, so split models are never offered there.

The split download was tested against a mock server and a real folder on the desktop. The Android worker and the iOS storage have not been run, so try a split model on a device before relying on it.

## Importing from Hugging Face

A model page on Hugging Face can open Llamatik with the model ready to review and download. The download goes on in the background, like the others. See [Open models from Hugging Face](../hugging-face-links/).
