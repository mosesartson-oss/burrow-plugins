# Reviewing a plugin for the Burrow gallery

Plain-language checklist for adding or updating a plugin in `burrow-plugins`.

## 1. Get the plugin folder

Download or clone the submitted plugin folder into a temporary working folder on your PC (never directly into a real burrow).

## 2. Read `manifest.json` and every file

- Check `manifest.json`:
  - Does `id`, `name`, `version`, `author`, and `description` make sense and avoid impersonating Burrow?
  - Do the requested **permissions** match what the plugin actually does?
  - If `network` is requested: does every listed domain make sense for the plugin's purpose?
- Read **every file** in the folder:
  - No obfuscated or minified plugin source code.
  - Known vendored third-party libraries (for example `three.module.js`) are fine **only** if they come from a known release and include their licence.
  - Check that `style` (if any) only restyles the app cleanly and has no hidden tricks.
  - Check that the plugin includes a clear licence.

## 3. Try it in a test burrow

1. Open Burrow on a throwaway test burrow (not your personal notes).
2. Go to **Settings › Plugins › Install from folder…** and pick the plugin folder.
3. Review the permissions, turn it on in the test burrow, and exercise every feature it offers.
4. Open **What has this plugin done** under the plugin card and confirm there are no unexpected blocked calls or errors.

## 4. Pack and add to `burrow-plugins`

From the Burrow project folder in Windows PowerShell (one command per line):

```powershell
npm run build
```

```powershell
node dist/cli.js plugin-pack <path-to-plugin-folder> . --gallery <path-to-burrow-plugins>
```

This validates the plugin, writes `plugins/<id>-<version>.burrowplugin`, and updates `index.json` with the SHA-256 hash, fingerprint, and sorted entries.

## 5. Check, commit, and push

From the `burrow-plugins` folder:

```powershell
git status
```

```powershell
git diff index.json
```

```powershell
git add index.json plugins
```

```powershell
git commit -m "Add <plugin-id> <version>"
```

```powershell
git push
```
