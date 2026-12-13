# Submitting a plugin to the Burrow gallery

Anyone can submit a Burrow plugin to this gallery. Artson reviews every submission before adding it.

## How to submit

Open a new GitHub Issue in this repository with:

1. **Plugin name and id** (from `manifest.json`).
2. **A link to the plugin folder** (for example a public GitHub repository and tag/commit, or a folder link).
3. **What it does** in 1–2 plain sentences.
4. **Permissions it asks for and why** each one is needed (especially any `read-*`, `write-*`, `clipboard`, or `network` hosts).
5. **How to test it** (a few quick steps to see it working).
6. **Licence** (each plugin keeps its own licence; include a `LICENSE` file or clear licence note in the plugin folder).

## Rules for submissions

- Source code must be readable (no obfuscated or minified code). Known vendored libraries (such as `three.js`) are allowed if unmodified and accompanied by their licence.
- Follow Burrow's plugin rules (valid `manifest.json`, within the 50 MB / 2,000 files limit, no hidden files, no external CDN loads).
- Ask only for the permissions the plugin genuinely needs.
- When you release an update, open a new issue with the updated link and a note about what changed (especially if permissions changed).
