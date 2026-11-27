# Language model setup

The assistant starts a small program called **llama-server** (from the open-source llama.cpp project) next to your game
and talks to it over localhost. The model file is a separate download. Nothing about either is bundled with the plugin.

## 1. Download llama-server

Get a **Windows** build from the llama.cpp releases page (https://github.com/ggml-org/llama.cpp/releases) and unzip it
into a folder. Release file names change; read the names on the page you download from.

| Build | Choose it when | Notes |
|---|---|---|
| **CPU** | Default for shipping; works everywhere | Slowest, but nothing else to install. |
| **Vulkan** | You want GPU speed on any vendor | One build for NVIDIA, AMD and Intel; needs only the GPU driver. |
| **CUDA** | NVIDIA only, fastest | Needs the matching CUDA runtime files next to the exe; driver requirements depend on the build. |

A GPU build shares video memory with your game. Test with a lower *Gpu Layers* value than "all", and consider CPU for
weaker machines. `llama-server --list-devices` shows what it detects.

## 2. Choose a model

Any instruction-tuned **GGUF** model works. For this plugin about **1.5B to 4B parameters at 4-bit** is the sweet spot.
During development we used **Qwen3.5-4B, Q4_K_M**. The 2B size suits low-end PCs and 9B suits menus with headroom.
A 4B model at 4-bit needs roughly 5 to 6 GB of memory in total.

**Check the licence** of the model you choose before you use or redistribute it. Qwen3.5's small models are listed as
Apache 2.0 on their model cards; confirm on the page you download from.

## 3. Fill in the settings

**Project Settings > Plugins > Settings Assistant > Backend > LLM Server**

| Setting | Value |
|---|---|
| Auto Launch Server | On |
| Server Executable | Path to `llama-server.exe` |
| Model Path | Path to the `.gguf` file |
| Context Size | 4096 or more (restart the server after changing) |
| Gpu Layers | 0 = CPU. Raise it to offload to the GPU. |

Paths may be absolute, or relative to the project folder, the project's `Content` folder or `Plugins/HeitezySettingsAssistant`.
`{Platform}` becomes `Win64` and `{ExeExt}` becomes `.exe`.

Press Play and open the chat. The status line goes *Loading the language model... N s*, then *Language model ready*.
Until then the offline assistant answers, so nothing blocks.

**It loads on demand.** By default the server starts when the player opens the assistant or sends a command, and stops
after *Idle Shutdown Minutes* (10) without use, giving the memory back. Turn *Lazy Start Server* off to load at game
start, or *Warm On Chat Open* off if you prefer to load only on the first command.

## Shipping the server and model with your game

The executable and the model must be **loose files on disk**: a program cannot run from inside a `.pak`, and the model
cannot be memory-mapped out of one.

1. Put the files in `YourProject/Content/AssistantRuntime/`.
2. **Project Settings > Packaging > Additional Non-Asset Directories To Copy** (not the "...To Package" list): add
   `AssistantRuntime` (relative to Content).
3. Set *Server Executable* to `AssistantRuntime/llama/<your folder>/llama-server{ExeExt}` and *Model Path* to
   `AssistantRuntime/<model>.gguf`. Package again.

If the packaged game says the server was not found, the log (`LogSettingsAssistant`) lists every place it looked and
what exists in the nearest folder. Package a **Development** build to get a log.

You are responsible for including llama.cpp's licence and your model's licence/attribution with your game.

## Optional: let players download the model on first run

Instead of shipping the model, you can offer a download. It never starts without the player pressing **Agree and
download**. Fill in **Backend > Model download**:

| Setting | |
|---|---|
| Model Download Url | Direct link to the `.gguf` file |
| Model Download Sha256 | The 64-character checksum from the model's download page. Required by default. |
| Model Download Size MB | Used for the progress bar and shown before the player agrees |
| Model License Summary | Model name, licence and source, shown to the player before they agree |

The download is resumable (Cancel keeps the partial file), saved under `Saved/SettingsAssistant/Models/`, and checked
against the checksum before it is used; a mismatch deletes it. It uses Windows' built-in `curl.exe`. The Setup tab's
health check flags a missing checksum, size or licence text. Make sure the model's licence permits this kind of
distribution.
