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
