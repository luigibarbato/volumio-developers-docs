---
sidebar_position: 10
title: Publish your plugin
---

## Publish your plugin

Every plugin reaches the store through a pull request to [volumio-plugins-sources-bookworm](https://github.com/volumio/volumio-plugins-sources-bookworm). Volumio's CI checks and builds it, and Volumio publishes it: you don't upload anything yourself.

### Open a pull request

1. Fork [volumio-plugins-sources-bookworm](https://github.com/volumio/volumio-plugins-sources-bookworm) on GitHub.
2. Put the plugin in a folder at the top of the repository, named as its `id`. To update a plugin, change its folder.
3. Raise `version` in `volumio-plugin.json`, or in `package.json` for a plugin without a manifest. Without a new version, the update never reaches the store.
4. If you changed the dependencies, run `npm install` in the plugin folder and commit the `package-lock.json` it writes. The build installs with `npm ci`, which fails when the lockfile does not match `package.json`.
5. Run `check` (see [Write a plugin with the SDK](/plugins/writing-a-plugin#check-it)) and fix every error.
6. Open a pull request that changes one plugin, and say what changed.

### What the CI does

For each plugin the pull request changes, the CI:

- builds one zip for each architecture the plugin declares, in Volumio's build container (Debian Bookworm, Node 20);
- runs the checks of the [plugin rules](/plugins/submission-checklist): the same `check` you run, with ShellCheck and a secret scan;
- writes every finding in the run summary of the pull request.

A pull request with errors is not published; warnings don't block. A plugin already in the store gets warnings for the problems it had before, and only new problems are errors.

### After the CI

A Volumio moderator reviews the pull request and publishes the zip the CI built to the beta channel. Once it has run well in beta, a moderator moves it to stable.

If the plugin needs an account or a token to work, write in the pull request that test credentials are available, and a moderator will ask for them privately. Never put them in the repository.

### Beta and stable channels

The store has a stable channel, for everyone, and a beta channel, for testers. To use the beta channel, open `http://<your volumio>/dev` and turn on "Plugins test mode".

### Questions

Ask in the [Plugins forum](https://community.volumio.com/c/plugins/53).
