# Quick start (about ten minutes)

You do not need to download anything to try it: the offline assistant works out of the box.

## 1. Install

1. Copy the `HeitezySettingsAssistant` folder into your project's `Plugins/` folder (or install it from Fab).
2. Open the project. If Unreal asks to rebuild the plugin, say yes. (Fab installs include the compiled plugin.)
3. **Edit > Plugins**, make sure *Settings Assistant* is enabled (Enhanced Input is enabled with it). Restart.

## 2. Try it

1. Press **Play**. Open the console with `~` and run `Assistant.Chat`. A chat window appears bottom-left.
2. Try: `set resolution to 1080p` (a 10-second *Keep these settings?* countdown starts), `turn off vsync`,
   `set shadows to low`, `a bit higher`, `undo`, `why is my image so blurry when I move the camera?` (it answers and
   offers fixes; say `yes` to apply them).
3. The line under the title shows what the assistant is using. With no model it says the language model is not set up
   and the offline assistant answers.

## 3. Check and set up your project

Open **Window > Developer Tools > Settings Assistant Setup**.

- **Health check** lists every problem and what to do about it.
- **Scan project** finds your Sound Classes, HUD widgets, Input Actions and colorblind collections and proposes
  entries; tick what you want and press **Add selected**.
- **Create starter Sound Classes** gives you a working audio hierarchy if you have none.

Details: [Setup tab and content](ContentSetup.md).

## 4. Put it in your menu

- **UMG:** add the **Assistant Chat Panel** widget (palette category *Settings Assistant*) to your pause or settings
  menu.
- **Blueprint:** the **Submit Assistant Command** node sends text and gives you *On Success*, *On Clarification* and
  *On Failed* pins. See [Customizing](Customizing.md).

## 5. Add the language model (optional, recommended)

Download llama-server and a model once, point two settings at them, and the assistant understands loose wording, typos,
several changes in one sentence and other languages. See [Language model setup](ModelSetup.md).

## 6. Measure it

**Window > Developer Tools > Settings Assistant Tests** runs a CSV of phrases through the offline parser and the model
and reports accuracy and speed. See [Test runner](TestRunner.md).

## 7. Package

Both the plugin and its settings are packaged normally. If you ship llama-server and a model with your game, follow the
packaging steps in [Language model setup](ModelSetup.md#shipping-the-server-and-model-with-your-game).
