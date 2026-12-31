# SojirohPlugins

Dalamud custom plugin repository for Sojiroh plugins.

Users should add this URL in Dalamud:

```text
https://sojiroh.github.io/SojirohPlugins/pluginmaster.json
```

Dalamud path:

```text
/xlsettings → Experimental → Custom Plugin Repositories
```

## Repository structure

```text
entries/
  TreasureRoute.json
pluginmaster.json
scripts/
  generate-pluginmaster.mjs
```

- `entries/*.json` contains one store entry per plugin.
- `pluginmaster.json` is the generated JSON array consumed by Dalamud.
- `scripts/generate-pluginmaster.mjs` validates entries and regenerates `pluginmaster.json`.

## Download counts

The published catalog shows how often each plugin was downloaded. The Pages workflow runs the generator with `--download-counts true`, which sets every `DownloadCount` to the downloads GitHub has counted for the plugin's release asset over all its releases. It runs on every push to `main` and every six hours.

The count includes updates, so it is downloads, not users. Deleting a release removes its downloads from the total. The `pluginmaster.json` committed here is generated without the flag and keeps the `DownloadCount` of the entries.

## Add another plugin

Add another file under `entries/` with a unique `InternalName`, then run:

```bash
node scripts/generate-pluginmaster.mjs
```

Push to `main`; GitHub Pages will publish the updated catalog.
