# Third-party notices

**This plugin contains no third-party source code and no third-party binaries.** Nothing in this package is licensed
by anyone other than the plugin's author, apart from the Unreal Engine modules it builds against (Epic Games,
under the Unreal Engine EULA).

## Components you install separately (not part of this package)

| Component | What it is used for | Licence | Where it comes from |
|---|---|---|---|
| **llama.cpp** (`llama-server`) | Runs the language model locally on the player's PC. The plugin starts it as a separate process and talks to it over localhost. | MIT (see the LICENSE file in the llama.cpp repository) | https://github.com/ggml-org/llama.cpp (download the Windows build you want) |
| **A language model file (GGUF)** | The model that interprets players' requests. | **Depends on the model you choose.** The plugin does not ship or require a specific model. Check the licence on the model's page before you use or redistribute it. | Model page of your choice (the README names one recommendation) |
| **curl.exe** | Only used by the optional in-game model download. | Ships with Windows 10 and 11 (curl licence) | Part of Windows; not distributed by this plugin |

If you ship llama.cpp or a model inside your own game (for example under `Content/AssistantRuntime`), **you** must
include their licence texts and any attribution the licences require. This plugin does not do that for you.

## Algorithms implemented in this plugin

- **SHA-256** (FIPS 180-4), used to verify a downloaded model file. Implemented from the specification in
  `Source/HeitezySettingsAssistant/Private/AssistantSha256.h`; no third-party code was copied.

## Data and network use

- The language model runs on the player's own computer. Player requests are sent only to `127.0.0.1` (the local
  llama-server).
- The only other network access is the **optional, opt-in** model download, started by the player, from the URL
  you configure in Project Settings.
