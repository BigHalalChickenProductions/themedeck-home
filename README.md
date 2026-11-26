# ThemeDeck Home

A personal fork of [ThemeDeck](https://github.com/BrenticusMaximus/ThemeDeck) by BrenticusMaximus for Decky Loader on the Steam Deck.

**What this fork adds:** PS5-style Home screen music. Highlight a game's tile on the Home screen and its ThemeDeck track starts playing. Open the game page and the same song keeps going without restarting. Library tabs and collections keep the original behaviour, and ambient music plays whenever the highlighted game has no track.

This fork installs as its own plugin ("ThemeDeckHome"), so updates to the original ThemeDeck never overwrite it. On first launch it imports your track assignments from the original ThemeDeck automatically.

## Install on the Steam Deck (first time)

1. In Decky, open **Settings → General** and turn on **Developer mode**.
2. Open **Settings → Developer → Install Plugin from URL** and enter:

   ```
   https://github.com/BigHalalChickenProductions/themedeck-home/releases/latest/download/ThemeDeckHome.zip
   ```

3. Uninstall the original **ThemeDeck** so the two don't both play music. (Install this fork first, so it can import your tracks.)

## Updating

Open **ThemeDeck Home** in the Quick Access menu and scroll to **Updates**. It checks this repository's latest release. When a newer version exists, press **Install update** and confirm Decky's prompt. The plugin also shows a notification shortly after startup when an update is available.

Your tracks and settings are kept across updates.

## Settings (Quick Access menu → ThemeDeck Home)

- **Play when selected on Home**: the PS5-style behaviour. Turn it off to get plain ThemeDeck behaviour back.
- Every other option works the same as in the original plugin.

## Publishing a new version

1. Edit the files and raise `"version"` in `package.json` (for example to `4.2.1`).
2. On GitHub, go to **Releases → Draft a new release**, create a tag that matches the version with a `v` in front (`v4.2.1`), and publish.
3. The **Package release** workflow checks that the tag matches `package.json`, builds `ThemeDeckHome.zip` and attaches it to the release within about a minute. If you didn't add the workflow, attach `ThemeDeckHome.zip` to the release yourself. The zip must contain a `ThemeDeckHome` folder.
4. On the Deck, press **Install update** in the plugin's **Updates** section.

`dist/index.js` is the compiled plugin that Decky runs, and `src/` holds the matching TypeScript source. If you edit `src/`, rebuild `dist/` with `pnpm install && pnpm build`. Otherwise, edit `dist/index.js` directly.

## Credits and licence

Based on ThemeDeck v4.0.0 by BrenticusMaximus, BSD-3-Clause (see `LICENSE`). The original README is kept as `README.original.md`.
