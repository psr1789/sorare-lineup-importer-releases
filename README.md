# Sorare Lineup Importer — releases

Browser extension for **Google Chrome** and **Mozilla Firefox** that imports the lineups prepared in the optimizer
platform into Sorare's NBA compose page by doing the manual steps for you: empty slot → search the player →
click the exact card → confirm. It picks the right competition for the page by itself.
You review the lineup and submit it yourself.

## Download

| Browser | File in the [latest release](https://github.com/psr1789/sorare-lineup-importer-releases/releases/latest) | Installation guide (PDF) | Updates |
|---|---|---|---|
| **Google Chrome** | `sorare-lineup-importer-<version>.zip` | [Installation-Guide-Chrome.pdf](guides/Installation-Guide-Chrome.pdf) | the icon shows **NEW**, three clicks to update |
| **Mozilla Firefox** (140+) | `sorare-lineup-importer-<version>.xpi` | [Installation-Guide-Firefox.pdf](guides/Installation-Guide-Firefox.pdf) | automatic |

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Chrome

### Install
1. Download the `.zip` of the [latest release](https://github.com/psr1789/sorare-lineup-importer-releases/releases/latest).
2. Unzip it; you get a `sorare-lineup-importer` folder. Keep it where it is (Chrome loads the extension from it).
3. Chrome → `chrome://extensions` → turn on **Developer mode** → **Load unpacked** → pick that folder.
4. Pin the extension from the puzzle menu to reach its popup (Paste JSON, settings).

### Update
When a new version is out, the extension's icon shows **NEW** and its popup shows a banner.
1. Click **Download** in the banner (or take the zip from the latest release).
2. Unzip it over the same folder, replacing the files.
3. Click **Reload** in the banner, then refresh the Sorare page.

Your list, ✓ marks and settings stay.

## Firefox

The Firefox version is signed by Mozilla (self-distributed, not listed on addons.mozilla.org), so it stays installed
and updates itself.

### Install
1. Download the `.xpi` of the [latest release](https://github.com/psr1789/sorare-lineup-importer-releases/releases/latest).
2. Drag it onto a Firefox window (or `about:addons` → ⚙ → **Install Add-on From File…**) and click **Add**.
3. Pin the extension from the puzzle menu. If its popup shows **Allow access to Sorare**, click **Allow access**.

### Update
Firefox installs new versions by itself, usually within a day (right away: `about:addons` → ⚙ → **Check for Updates**).
Your list, ✓ marks and settings stay.

## Files here
- `version.json`: the newest version, read by installed extensions to show the update notice. Nothing about you is sent.
- `updates.json`: Firefox's update manifest for the signed add-on.
- `guides/`: the installation guides as PDF.
- Releases: per version, the Chrome zip and the signed Firefox `.xpi`.
