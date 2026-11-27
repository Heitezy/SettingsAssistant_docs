# Setup tab and content

Most settings need nothing from you. Volumes, HUD elements, key rebinding and colorblind mode need *your* content to be
connected. The **Settings Assistant Setup** tab (**Window > Developer Tools**) finds it, checks it and helps create it.

## The Setup tab

1. **Health check** lists everything wrong or missing, worst first, with what to do. Press **Re-check** after a fix.
   The same list is available in game with the console command `Assistant.Check`.
2. **Scan project** reads your `/Game` content and proposes entries: Sound Classes (music, dialogue, SFX, UI, ambience,
   master), HUD widget blueprints (compass, minimap, crosshair, health, ammo, objectives, subtitles, hints), Input
   Mapping Contexts and Input Actions with Player Mappable Key Settings, and colorblind collections. Untick what you
   don't want, press **Add selected**. Entries are written to `Config/DefaultGame.ini`.
3. **Starter content** creates assets under `/Game/SettingsAssistant` and assigns them.

What it cannot do: create widgets, post-process materials or Input Actions for you.

## Audio

Each volume setting changes one **Sound Class** (and its children).

- Give every sound a Sound Class, and make the classes children of **one root class**.
- Point **Audio Channels > Audio.Master** at that root. The default points at the engine's own Master class, which only
  affects sounds whose classes sit under it, so your own classes would ignore the master volume. The health check says
  so.
- No hierarchy yet? **Create starter Sound Classes** makes `SC_AssistantMaster` with Music, Dialogue, SFX and UI
  children and assigns all of them. Then set the Sound Class on your Sound Waves or Sound Cues.

Volumes are applied through a runtime Sound Mix, so your assets are not modified.

## HUD (show / hide)

Set **HUD Elements > (entry) > Widget Class** to your widget (or let **Scan project** do it). "Remove the compass"
collapses every live instance of that widget and keeps it hidden if the HUD is rebuilt (for example on respawn). The
choice is saved and re-applied on every map.

## Key rebinding

Enhanced Input refuses rebinding unless **all three** are true:

1. **Project Settings > Engine > Enhanced Input > Enable User Settings** is on.
2. The Input Action (for example `IA_Jump`) has **Player Mappable Key Settings** with a name (for example `Jump`). Open the
   asset and set it, or set it on the mapping inside the Input Mapping Context.
3. The Input Mapping Context is listed in **Settings Assistant > Input Mapping Contexts** (needed when your game adds
   contexts with plain `AddMappingContext`, as the Third Person and First Person templates do).

The *Mapping Name* of the entry in **Key Bindings** must equal the Player Mappable Key Settings name. **Scan project**
proposes entries for every action that qualifies and lists the ones that don't.

Limits: the plugin cannot read the current key, so undoing a first rebind cannot restore the original key; conflict
detection is left to Enhanced Input.

## Colorblind mode

1. **Create starter colorblind collection** (or make a Material Parameter Collection with a scalar `ColorblindMode`).
   The assistant writes 0 = Off, 1 = Protanopia, 2 = Deuteranopia, 3 = Tritanopia into it.
2. Make a **post-process material**: Material Domain *Post Process*, Blendable Location *After Tonemapping*. Add
   *SceneTexture: PostProcessInput0*, a *Collection Parameter* node reading `ColorblindMode`, and a **Custom** node
   (inputs `Color` as float3, `Mode` as scalar, output type float3) with the code below. Plug the result into *Emissive
   Color*.
3. Add the material to a **Post Process Volume** (Infinite Extent) under *Post Process Materials*, or to your camera.

This is an **illustrative starting point, not a validated correction**: it simulates the deficiency and shifts the lost
information into channels that remain visible, a common technique that suits red-green modes best. Test with players who
have the condition before you ship it, and tune the tritanopia handling for your game's palette.

```hlsl
float3 c = Color;
// RGB -> LMS
float L = 17.8824*c.r + 43.5161*c.g + 4.11935*c.b;
float M = 3.45565*c.r + 27.1554*c.g + 3.86714*c.b;
float S = 0.0299566*c.r + 0.184309*c.g + 1.46709*c.b;
// simulate the deficiency
float Ls = L, Ms = M, Ss = S;
if (Mode > 0.5 && Mode < 1.5)      { Ls = 2.02344*M - 2.52581*S; }        // protanopia
else if (Mode > 1.5 && Mode < 2.5) { Ms = 0.494207*L + 1.24827*S; }       // deuteranopia
else if (Mode > 2.5)               { Ss = -0.395913*L + 0.801109*M; }     // tritanopia
// LMS -> RGB
float3 sim;
sim.r =  0.0809444479*Ls - 0.130504409*Ms + 0.116721066*Ss;
sim.g = -0.0102485335*Ls + 0.0540193266*Ms - 0.113614708*Ss;
sim.b = -0.000365296938*Ls - 0.00412161469*Ms + 0.693511405*Ss;
// move the lost information into channels that stay visible
float3 err = c - sim;
float3 shifted = c + float3(0.0, 0.7*err.r + err.g, 0.7*err.r + err.b);
return Mode < 0.5 ? c : shifted;
```

## Console variables

**Console Variables** exposes any console variable as an on/off or a numeric setting (render scale and motion blur are
included). Add your own: id, display name, synonyms, the cvar name, and the range or on/off values.
