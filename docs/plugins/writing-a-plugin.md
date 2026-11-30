---
sidebar_position: 2
title: Write a plugin with the SDK
---

## Write a plugin with the SDK

The [Volumio plugin SDK](https://github.com/volumio/volumio-plugin-sdk) creates a plugin, checks it against the [plugin rules](/plugins/submission-checklist), and installs it on a Volumio of your network. It runs on your computer: you don't need SSH or a clone of anything on the device.

You need:

- Node.js 20 or later (22 or later for `deploy` and `logs`)
- A Volumio 4 device on the same network, to try the plugin
- A GitHub account, to publish it

### Before you write code

Volumio keeps one plugin per function: one Spotify plugin, one Radio Paradise plugin. Look for your plugin's function in the [function registry](https://github.com/volumio/volumio-plugin-sdk/blob/main/registry/functions.json).

- A plugin already covers it: improve that plugin instead of writing a new one.
- No function fits: propose the plugin in the [Plugins forum](https://community.volumio.com/c/plugins/53) before you write it. Say what it does and which services it calls.

### Create the plugin

```bash
npx --package=@volumio/plugin-sdk volumio-plugin init my_plugin \
  --id my_plugin --type music_service --function my-function \
  --title "My plugin" --description "What it does, in one sentence"
```

- `--id`: letters, digits and underscores, no hyphens. It is also the plugin's folder on the device.
- `--type`: `music_service` for a source of music in Browse; otherwise `audio_interface`, `system_controller`, `system_hardware`, `user_interface` or `miscellanea`.
- `--function`: the function's `id` in the registry.

`init` writes a plugin that runs on today's Volumio and passes every check:

| File | What it is |
| --- | --- |
| `volumio-plugin.json` | The manifest: id, version, function, permissions, system packages, hosts |
| `index.js` | The plugin: the class Volumio creates and calls |
| `UIConfig.json`, `config.json`, `i18n/` | The settings page, the saved values, the text in each language |
| `install.sh`, `uninstall.sh` | Run as root when the plugin is installed and removed |
| `test/` | Tests against a fake Volumio: `npm test` |
| `AGENTS.md`, `VOLUMIO_API.md`, `CLAUDE.md` | Instructions for coding agents: see [Write a plugin with AI](/plugins/ai) |
| `README.md`, `LICENSE` | What the plugin does and how to set it up; the licence (MIT by default) |

A `music_service` also gets Browse, play and search, with placeholder tracks in `catalog.json` to replace with your service.

You edit `volumio-plugin.json`, never the `name`, `version` or `volumio_info` of `package.json`: the build writes them from the manifest. `package.json` holds the dependencies and the scripts.

### Check it

```bash
npm test
npx --package=@volumio/plugin-sdk volumio-plugin check .
```

`check` runs the checks Volumio runs on every pull request. Each finding has a `fix:` line. Errors must be fixed; warnings and `todo` lines don't block. A plugin cannot switch a check off: inline `eslint-disable` comments, `# shellcheck disable` directives and `.shellcheckrc` are ignored.

### Try it on your Volumio

```bash
npx --package=@volumio/plugin-sdk volumio-plugin deploy volumio.local .
npx --package=@volumio/plugin-sdk volumio-plugin logs volumio.local --seconds 30
```

`deploy` builds the plugin, installs it on the device, starts it and prints what the device logged meanwhile. It exits with an error when the plugin did not start. A plugin already on the device is updated and keeps its settings; the device then reboots to load the new code, which stops the music for a minute or two. `logs` prints the device's log as it is written.

### Publish it

Open a pull request: see [Publish your plugin](/plugins/plugin-publishing).

### Plugins written before the SDK

A plugin with only a `package.json` keeps working. `check` reads it as it is: the fields only the manifest has, `function` and `permissions`, show as `todo`. Moving it to `volumio-plugin.json` is optional for now.

The `volumio plugin` utility on the device still installs and refreshes a plugin for testing. Don't use `volumio plugin submit`: publishing now goes through a pull request.
