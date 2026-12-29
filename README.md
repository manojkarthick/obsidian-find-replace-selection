# Find + Replace in Selection

Find and replace within the selected text in Obsidian.

## Usage

1. Select the text to search within. Multiple selections work too.
2. Run **Find and replace in selection** from the command palette, or assign it a hotkey.
3. Enter the text to find and its replacement. Matches inside the selection are highlighted in the note, and the dialog shows how many there are. Use the arrow buttons to jump between them.
4. Click **Replace** to replace the current match and move to the next one, or press **Enter** or click **Replace all** to replace every match. One undo reverts a Replace all.

Drag the dialog by its title to move it out of the way. It stays there for the rest of the session.

Matching is literal and ignores case, the same as Obsidian's built-in search.

The plugin uses only Obsidian's public API.

## Install

In Obsidian, open **Settings → Community plugins → Browse**, search for **Find + Replace in Selection**, then install and enable it. You can also open its [directory page](https://community.obsidian.md/plugins/find-replace-in-selection).

### Beta builds with BRAT

To try changes before they reach the directory:

1. Install [BRAT](https://tfthacker.com/BRAT) from Community plugins.
2. Run **BRAT: Add a beta plugin for testing** and enter `manojkarthick/obsidian-find-replace-selection`.
3. Turn on **Find + Replace in Selection** in Community plugins.

## Release

Releases are managed by [release-please](https://github.com/googleapis/release-please). Pushing conventional commits to `master` keeps a release PR open with the next version and changelog (`fix:` for patch, `feat:` for minor, `feat!:` or `BREAKING CHANGE:` for major; pre-1.0, breaking changes bump minor). Merging the release PR creates the bare semver tag, publishes the GitHub release, builds the plugin, and uploads `main.js`, `manifest.json`, and `styles.css`.

`versions.json` is not updated by release-please. Add an entry by hand only in a PR that raises `minAppVersion`.
