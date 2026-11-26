# ThemeDeck Home

A personal fork of [ThemeDeck](https://github.com/BrenticusMaximus/ThemeDeck) by BrenticusMaximus for Decky Loader on the Steam Deck.

**What this fork adds:** PS5-style Home screen music. Highlight a game's tile on the Home screen and its ThemeDeck track starts playing. Open the game page and the same song keeps going without restarting. Library tabs and collections keep the original behaviour, and ambient music plays whenever the highlighted game has no track.

This fork installs as its own plugin ("ThemeDeck Home"), so updates to the original ThemeDeck never overwrite it. On first launch it imports your track assignments from the original ThemeDeck automatically.

## Install / update on the Steam Deck

1. In Decky, open **Settings → General** and turn on **Developer mode**.
2. Open **Settings → Developer → Install Plugin from URL** and enter:

   ```
   https://github.com/BigHalalChickenProductions/themedeck-home/releases/latest/download/ThemeDeckHome.zip
   ```

3. Uninstall the original **ThemeDeck** so the two don't both play music. (Install this fork first, so it can import your tracks.)

To update, publish a new release here, then repeat step 2 with the same URL.

## Settings (Quick Access menu → ThemeDeck Home)

- **Play when selected on Home**: the PS5-style behaviour. Turn it off to get plain ThemeDeck behaviour back.
- Every other option works the same as in the original plugin.

## Publishing a new version

1. Edit the files and bump `"version"` in `package.json`.
2. On GitHub, go to **Releases → Draft a new release**, create a new tag (for example `v4.1.4`) and publish.
3. The **Package release** workflow builds `ThemeDeckHome.zip` and attaches it to the release within about a minute.

`dist/index.js` is the compiled plugin that Decky runs, and `src/` holds the matching TypeScript source. If you edit `src/`, rebuild `dist/` with `pnpm install && pnpm build`. Otherwise, edit `dist/index.js` directly.

## Credits and licence

Based on ThemeDeck v4.0.0 by BrenticusMaximus, BSD-3-Clause (see `LICENSE`). The original README is kept as `README.original.md`.
