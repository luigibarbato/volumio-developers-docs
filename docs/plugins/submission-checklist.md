---
sidebar_position: 13
title: Plugin rules
---

## Plugin rules

Every plugin follows these rules. Most are checked by a tool, the same on your computer and on Volumio's CI; the others will be checked by tests on real devices.

:::info Draft
These rules are a draft. Tell us what is wrong, missing or unclear in the [Plugins forum](https://community.volumio.com/c/plugins/53) before they block anything.
:::

### Principles

1. **One plugin per function.** A device never runs two plugins that do the same job. Before you build, check the [function registry](https://github.com/volumio/volumio-plugin-sdk/blob/main/registry/functions.json): if a plugin for that function exists, improve it instead.
2. **Propose before you build.** A new plugin starts with a short proposal in the forum: what it does, its function, the services it calls.
3. **Volumio stays up.** A plugin never crashes Volumio, even when the service it calls stops working or the network is not ready yet. It reports the error, retries when the network is back, and stops cleanly.
4. **Only add, never modify.** A plugin creates files and installs packages of its own. It never changes, overwrites or removes what ships in the Volumio image, nor another plugin's files. Uninstall removes exactly what install added. A fix to Volumio itself is a pull request to Volumio.
5. **Everything in the package.** Dependencies ship inside the plugin, built for each architecture. Nothing runs a package manager at install time; system packages come only from APT.
6. **Declare what you do.** Every host the plugin talks to, every system package, file outside its folder, service and permission is written in `volumio-plugin.json`. Users and moderators read it before they install.
7. **Built by Volumio, installed from the store.** The zip users install is built by Volumio's CI from your pull request. Installing by hand or over SSH is for development only: don't tell users to do it.
8. **Checks, not opinions.** Every rule is checked by a tool that says how to fix it, at every update. A plugin cannot switch a check off.
9. **Plain for users.** Every text the user sees is translatable, English first, and settings use Volumio's settings page.

### Checks

Each check has a gate number. *Now* means `volumio-plugin check` and the CI run it today; *Later* means it waits for a test that is not built yet.

| Gate | What it checks | When |
| --- | --- | --- |
| G1 | The manifest and the files a plugin must have | Now |
| G2 | The code, `install.sh`, secrets, dependencies and licences | Now |
| G3 | The build: lockfile, native modules for each architecture | Now |
| G4 | What installing the plugin really changes on a device | Later |
| G5 | That the plugin survives faults: no network, a service that stops answering | Later |
| G6 | Audio playback, for audio plugins | Later |
| G7 | Install, play, update and uninstall on each Volumio product family | Later |
| G8 | An AI review of code quality, error handling and settings | Later |

### Manifest

| Rule | Checked by | When |
| --- | --- | --- |
| The plugin has a `volumio-plugin.json` that matches the schema, with no other fields | `G1.schema` | Now |
| `function` is one entry of the function registry | `G1.function` | Now |
| `engines.volumio` is a semver range, and `engines.api` is `"1"` | `G1.engines`, `G1.schema` | Now |
| `package.json` sets no `name`, `version` or `volumio_info`: the build writes them from the manifest | `G1.package-json` | Now |
| The plugin has a README and a LICENSE file | `G1.file.readme`, `G1.file.license` | Now |
| The built package has `main` set to `index.js`, and `i18n/strings_en.json` | `G1.main`, `G1.file.i18n` | Now |
| Every host the plugin connects to, streams included, is listed in `network` | G4 | Later |
| `version` (semver) goes up with each release | Moderators | Now |

### Code

| Rule | Checked by | When |
| --- | --- | --- |
| Log with `this.logger`, never `console.log` | `G2.js.console-log` | Now |
| Run a program with `execFile` or `spawn` and its arguments as a list: no `exec`, no `shell: true`. A value from the settings never reaches a shell | `G2.js.shell` | Now |
| No blocking calls: no `execSync`, `execFileSync` or `spawnSync`, no synchronous network calls. They freeze playback and the UI | `G2.js.sync-exec` (network calls: G8) | Now |
| No `process.exit`, and no process-wide `uncaughtException` or `unhandledRejection` handlers | `G2.js.process-exit`, `G2.js.global-handler` | Now |
| Never replace a Volumio method (`this.commandRouter.something = …`) | `G2.js.command-router-override` | Now |
| No private key or service token in any file: a key the service needs is typed by the user in the settings | `G2.secret` | Now |
| A long-running program runs as a systemd unit the plugin declares, never as a child process of the plugin | G8 | Later |
| No password piped into sudo (`echo volumio \| sudo -S`) | G8 | Later |

### install.sh

| Rule | Checked by | When |
| --- | --- | --- |
| POSIX `sh`, since Volumio runs it with dash: `set -e`, no `pipefail`, no `\|\| true`, no ShellCheck warnings | `G2.shell.*`, `G2.shellcheck.*` | Now |
| System packages only as `apt-get install -y <package>`, each named in full and listed in `system.apt`. No npm, pip, dpkg or local `.deb` | `G2.shell.*` | Now |
| Every download is checked with `sha256sum -c` | `G2.shell.*` | Now |
| Never write a sudoers rule | `G2.shell.*` | Now |
| Never change, overwrite or remove a file or package that ships in the Volumio image (`/boot`, `/etc/asound.conf`, `mpd.conf`, …) or another plugin's files | G4 | Later |
| Uninstall removes exactly what install added, and nothing else | G4 | Later |

### Dependencies

| Rule | Checked by | When |
| --- | --- | --- |
| `package-lock.json` is committed | `G3.lockfile` | Now |
| No high or critical `npm audit` advisory in production dependencies | `G2.audit` | Now |
| Every production dependency has a licence; GPL-family and unknown licences are flagged | `G2.licence` | Now |
| Dependencies ship inside the package; native modules are built for every architecture the manifest declares | `G3.native-arch` | Now |
| Nothing is downloaded at runtime without a pinned version and a checksum | G4, G8 | Later |

### Plugin API

| Rule | Checked by | When |
| --- | --- | --- |
| Every method Volumio calls returns a kew promise: no `async` method, no native `Promise` | G7 | Later |
| `onVolumioStart` and `onStart` resolve within seconds and do long work afterwards: at boot Volumio waits 30 seconds for all plugins | G5 | Later |
| The plugin acts only between `onStart` and `onStop`; `onStop` releases everything: timers, sockets, child processes, Browse entries | G5 | Later |
| Call only the `commandRouter` methods the plugin API lists, and never `require` Volumio's own files | G8 | Later |
| Every text the user sees is an i18n key, with English always present; no placeholder title, description or README | G8 | Later |
| A `music_service`'s URIs start with `music_service/<id>`; `search` never rejects and puts a time limit on each request | G7 | Later |
| The plugin does not depend on the network being ready at start: a login retries when the network is back | G5 | Later |

### Audio

| Rule | Checked by | When |
| --- | --- | --- |
| A plugin that touches AAMP passes the audio test with Fusion DSP on, in every audio format | G6 | Later |
| A plugin that shows a spectrum or VU meter uses Volumio's analyzer module, once it is published | Moderators | Later |

### Publishing

| Rule | Checked by | When |
| --- | --- | --- |
| Every release goes through a pull request to the sources repository: Volumio's CI builds it and Volumio publishes it | CI | Now |
| A plugin that needs an account or a token comes with test credentials, sent privately | Moderators | Now |
| Inline `eslint-disable` comments, `# shellcheck disable` directives and `.shellcheckrc` are ignored | All gates | Now |

### Plugins already in the store

A plugin already in the store gets warnings, not errors, for the problems it had when these rules arrived. Any new problem is an error.
