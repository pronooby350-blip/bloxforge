# BLOXFORGE

**Build beyond the blocks.** A block-game modding platform that runs entirely in the browser.

- **Mod Builder**: six steps (type → info → PNG assets → behavior → preview → generate) for 16 mod types
- **Submission codes**: unique `BFX-XXXX-XXXX-XXXX` codes with a check character, each tied to a saved mod package
- **Submit, Explore, mod pages**: publish, search, filter, like, comment and download
- **Downloads**: a full JSON package with embedded PNGs, plus a starter-code ZIP (Fabric Java skeleton and/or Bedrock add-on)
- **Community board**, notifications, profile, settings, documentation and a mobile menu

## Hosting

The whole site is in `index.html`. Turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Storage

This build uses **browser-only storage** (`localStorage`). Every visitor's drafts, published mods, likes and comments stay in their own browser. To share mods between visitors, connect a backend such as Firebase or Supabase. The data layer (`LocalDB` in `index.html`) is small and easy to swap out.

## Notes

The starter code is a template: it still needs to be built and tested with your loader's toolchain. BLOXFORGE is an independent fan tool and is not affiliated with Mojang or Microsoft.

## Play your mods in BlockForge

Download your mod package (success screen → "Download package (for BlockForge)"). Then, in the BlockForge game, open **Mod Submissions**, enter your BFX code and attach the package.

## Play BlockForge

The game lives in [`/game`](https://pronooby350-blip.github.io/bloxforge/game/).

- **Install it as an app:** open the game in Chrome or Edge and click *Install as App* on the main menu (or the install icon in the address bar). It then opens in its own window and works offline.
- **Multiplayer:** Main menu → *Multiplayer*, or Pause → *Open to Multiplayer*. Share the 6-letter code; up to 8 players. Block edits, chat (press T), time, weather, PvP and installed mods are shared. Mobs are simulated on each player's own device.
- **Mods:** in the game, open **Mods → Make a Mod**: pick a type, draw a 16×16 picture, tap a few choices, done. To share, click **Download** to get a `.bfmod` file. Friends add it with **Mods → Add a Mod File**, or by dragging the file onto the game (if they installed the app, double-clicking the file opens it in the game). No codes needed.
