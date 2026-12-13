# Burrow Plugin Gallery (`burrow-plugins`)

This repository is the curated plugin gallery for [Burrow](https://github.com/mosesartson-oss/burrow), a fully local notes app. It is a plain public GitHub repository — no server, no accounts, and free to run.

## How to install a plugin in Burrow

1. Open Burrow and go to **Settings › Plugins**.
2. Click **Browse gallery**.
3. Pick a plugin and click **Install**.
4. Review the plugin's permissions, author, and fingerprint, then click **Install**.
5. Turn the plugin on for the burrows where you want to use it (or click **Try it** first).

Burrow checks each `.burrowplugin` file's SHA-256 hash before unpacking it and confirms the plugin's manifest matches the gallery listing before showing the install screen.

## Trust and review

- **Every plugin here is reviewed by Artson** before it is added or updated (see [REVIEWING.md](REVIEWING.md)).
- **Authors are not verified.** Burrow always displays authors as `(not verified)`.
- Even for gallery plugins, always read the requested permissions before turning a plugin on, and remember **`Ctrl+Alt+Esc`** pauses all plugins immediately.

## Want to submit a plugin?

See [SUBMITTING.md](SUBMITTING.md).

## Licences

This repository's gallery files (`README.md`, `REVIEWING.md`, `SUBMITTING.md`, `index.json`) are under the MIT Licence (see [LICENSE](LICENSE)). **Each plugin package in `plugins/` keeps its own licence** as chosen by its author.
