Português: [README.pt.md](README.pt.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Almighty Web Edit logo"></p>

# Almighty Web Edit

**Edit the text of any open page in the browser.** A small extension for Opera and Chrome switches the page into edit mode. Changes stay in the browser and are lost on reload.

Opera and Chrome · No account · No cloud

## Screenshots

![Editing a headline on a demo page](docs/screenshots/en/edit.png)

![The Status tab](docs/screenshots/en/status.png)

![The Settings tab](docs/screenshots/en/settings.png)

## What it solves

Trying a new headline, checking a long name in a layout, fixing a typo before a screenshot is slow with developer tools. One click turns the page into an editor.

## How it works

1. The icon or **Alt+Shift+E** turns editing on.
2. A blue `ON` badge shows that editing is active.
3. A click in any text allows typing into it.
4. A second click or key press turns editing off.
5. A reload restores the original.

## Features

- **One click.** Toolbar icon or shortcut turns editing on and off.
- **ON badge.** Visible state of the edit mode.
- **Frames.** Same-origin iframes switch together with the page.
- **Nothing saved.** Changes are gone after a reload.
- **Monitoring.** Log and resource chart, can be switched off.
- **Problem report.** Private data removed from text, preview before sending.

## Privacy and data

The extension acts only on the active page (`activeTab` permission). Page content is never kept or sent. Settings, use counts and the log stay in the browser. The only network request is the update check (GitHub), on opening About or with **Check now**, without token or cookies. It only checks: nothing is downloaded or installed. Off switch: About > **Automatic check**. No analytics, no content scripts.

## Languages

The interface lives in plain language files. Anyone can add a missing language without changing the application. See [Add a language](docs/manual.md#add-a-language).

## Get it

- Download: [latest release](https://github.com/pmsnascimento/almighty-web-edit/releases/latest) (`almighty-web-edit-opera.zip` or `almighty-web-edit-chrome.zip`).
- Manual: [English](docs/manual.md) · [Português](docs/manual.pt.md)
- Quick start: unzip to a permanent folder, load it unpacked from the extensions page in Developer mode, then click the icon.

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

Manifest V3 · JavaScript · `activeTab` and `scripting` permissions · No content scripts
