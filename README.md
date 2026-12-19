# Digital World

Digimon Adventure flavored mods for Claude Code. One marketplace holds them.

| Plugin | Version | What it does |
| --- | --- | --- |
| [digi-theme](plugins/digi-theme/README.md) | [![digi-theme version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fboggylp%2Fdigital-world%2Fmain%2Fplugins%2Fdigi-theme%2F.claude-plugin%2Fplugin.json&query=%24.version&label=&prefix=v)](plugins/digi-theme/CHANGELOG.md) | A pixel partner above the prompt that hatches and digivolves as the context window fills, and a watercolor-sky look with charts, flow graphs, inline images and clickable paths |
| [paste-path](plugins/paste-path/README.md) | [![paste-path version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fboggylp%2Fdigital-world%2Fmain%2Fplugins%2Fpaste-path%2F.claude-plugin%2Fplugin.json&query=%24.version&label=&prefix=v)](plugins/paste-path/CHANGELOG.md) | Paste a clipboard image as its saved file path, with one PowerShell 7 process |

## Install

At the prompt of a Claude Code session:

```text
/plugin install digi-theme --marketplace boggylp/digital-world
```

## Development

The plugins are npm workspaces under `plugins/`. Their unit tests live in `tests/<plugin>/` so the installed plugins ship without them.

```sh
npm install
npm test
npm run typecheck
```

## Releases

Each plugin has its own version, set only in its `.claude-plugin/plugin.json`. Claude Code updates an installed plugin only when that string changes.

To release a plugin:

1. Raise `version` in its `plugin.json`: patch for fixes, minor for new features, major for breaking changes.
2. Add the release to its `CHANGELOG.md`.
3. Land the change on `main`, then run `claude plugin tag --push` in the plugin folder. It creates a `<plugin>--v<version>` tag.

## License

The code is [MIT](LICENSE). It does not cover the sprites or the Digimon characters, whose owners [CREDITS.md](plugins/digi-theme/CREDITS.md) names.
