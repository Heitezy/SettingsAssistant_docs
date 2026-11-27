# Settings Assistant

A settings menu players can talk to. They type "set resolution to 2K", "lower the music", "rebind sprint to Shift",
"remove the compass" or ask "why is my image so blurry when I move the camera?", and the game's real settings change.

- **A local language model decides what the player means; your code decides what is allowed.** The model only
  proposes. A validator checks every value, every change can be undone, and risky ones (resolution, window mode) revert
  on their own unless the player keeps them.
- **It works with no model at all.** A built-in offline parser handles common commands and questions, so a buyer can try
  it in five minutes. Add the language model for loose wording, typos, several changes in one sentence, and other languages.
- **Everything stays on the player's PC.** The model runs locally; the only network use is an optional, opt-in model
  download.
- **Built for your game.** Register your own settings in Blueprint or C++, describe them, and add troubleshooting notes
  so the assistant can explain *your* options.

**Platform:** Windows 64-bit. **Engine:** Unreal Engine 5.8.
**Requires:** the Enhanced Input plugin (enabled automatically).

## Start here

1. [Quick start](Docs/QuickStart.md): ten minutes, no download needed.
2. [Setup tab and content](Docs/ContentSetup.md): audio, HUD, key rebinding, colorblind mode.
3. [Language model setup](Docs/ModelSetup.md): llama-server, choosing a model, packaging, optional first-run download.

## License

* **Documentation:** The text, images, and guides in this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org).
* **Code Snippets:** Any example code snippets provided within the documentation may be freely used and modified in your Unreal Engine projects.
* **Plugin Software:** **[Settings Assistant]** is a commercial product and is **not** covered by the CC BY 4.0 license. Use of the plugin itself is governed separately by the **[Fab Standard License / Custom EULA]** included with your purchase.

## Third-party software

This plugin contains no third-party code or binaries. llama.cpp (MIT) and the language model you choose are downloaded
separately; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Support

heitezy@gmail.com
