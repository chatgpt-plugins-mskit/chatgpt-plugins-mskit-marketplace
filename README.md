# chatgpt-plugins-mskit-marketplace

A **Codex plugin marketplace** for the `chatgpt-plugins-mskit` plugins. It is a thin catalog: the marketplace manifest lives in this repository, and each plugin is fetched from its own GitHub repository, so plugins keep their own version history and release cadence.

## Manifest

```
.agents/plugins/marketplace.json   # Codex-native marketplace manifest (the only file Codex reads here)
```

Codex reads the marketplace from `.agents/plugins/marketplace.json`. Each entry points at a plugin repository with a Git-based source, and carries an installation / authentication policy and a category:

| Source type | Use when the plugin lives... |
|-------------|------------------------------|
| `url`       | at the root of a GitHub repository |
| `git-subdir`| in a subdirectory of a GitHub repository |
| `local`     | inside this marketplace repository |

## Catalog

| Plugin | Source | Category | Description |
|--------|--------|----------|-------------|
| `mskit-trade` | `chatgpt-plugins-mskit/chatgpt-plugins-mskit-trade` | Productivity | Foreign trade customer development: seven specialist subagents and eight skills covering company profiling, overseas buyer sourcing, background checks, Teyi list processing, workbench ingestion, outreach emails, bounce governance, follow-up cadence and client / regional reports. |
| `mskit-ima` | `chatgpt-plugins-mskit/chatgpt-plugins-mskit-ima` | Productivity | Unified IMA OpenAPI skill for notes and knowledge base management (search, create, append, upload files, add web pages). |
| `mskit-seedream` | `chatgpt-plugins-mskit/chatgpt-plugins-mskit-seedream` | Productivity | Seedream image generation: bundled MCP server for text-to-image, image-to-image, multi-image fusion, sequential generation and layer decomposition, plus the image-generation skill. |

## Add the marketplace in Codex

Register it by GitHub shorthand (or by Git URL), then open the plugin catalog in Codex, select this marketplace and install the plugins you want:

```bash
codex plugin marketplace add chatgpt-plugins-mskit/chatgpt-plugins-mskit-marketplace
```

Other useful commands:

```bash
codex plugin marketplace list      # show configured marketplaces and their resolved roots
codex plugin marketplace upgrade   # refresh marketplace snapshots
codex plugin marketplace remove chatgpt-plugins-mskit
```

When this repository is opened as the project root, the same manifest is also picked up automatically as the repository marketplace.

## Add a plugin to this catalog

1. Publish the plugin to its own GitHub repository. It must contain a `.codex-plugin/plugin.json` manifest at the plugin root.
2. Append an entry to `plugins[]` in `.agents/plugins/marketplace.json`. A plugin at a repository root uses the `url` source:

   ```json
   {
     "name": "my-plugin",
     "source": {
       "source": "url",
       "url": "https://github.com/chatgpt-plugins-mskit/my-plugin.git",
       "ref": "main"
     },
     "policy": {
       "installation": "AVAILABLE",
       "authentication": "ON_INSTALL"
     },
     "category": "Productivity"
   }
   ```

   A plugin inside a repository subdirectory uses `git-subdir` instead, with an additional `path`:

   ```json
   {
     "name": "my-plugin",
     "source": {
       "source": "git-subdir",
       "url": "https://github.com/chatgpt-plugins-mskit/my-plugins.git",
       "path": "./plugins/my-plugin",
       "ref": "main"
     },
     "policy": {
       "installation": "AVAILABLE",
       "authentication": "ON_INSTALL"
     },
     "category": "Productivity"
   }
   ```

3. Add a row for the plugin to the catalog table above.
4. Commit and push, then run `codex plugin marketplace upgrade` and restart Codex.

## Notes

- `name` entries must be unique across the marketplace, and the marketplace `name` is the key Codex uses under `~/.codex/plugins/cache/`, so keep both in kebab-case and stable.
- An entry's `name` must exactly match the plugin's own `name` in root `plugin.json` (and the compatibility `.codex-plugin/plugin.json`). A mismatch makes install fail with `plugin.json name ... does not match marketplace plugin name ...`.
- Every entry needs `policy.installation`, `policy.authentication` and `category`.
- Git-based entries accept a `ref` or a full 40-character commit `sha`. Use `ref` to follow a branch, or `sha` to pin a release.
- If Codex cannot resolve an entry's source (for example the plugin repository has no `.codex-plugin/plugin.json` on that ref, or the repository is not accessible to you), it skips that entry rather than failing the whole marketplace.
- Codex installs plugins into `~/.codex/plugins/cache/$MARKETPLACE_NAME/$PLUGIN_NAME/$VERSION/` and stores their enabled state in `~/.codex/config.toml`.

## License

MIT
