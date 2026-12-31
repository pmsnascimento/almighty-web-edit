# Web Edit user manual

The summary is in the [README](../README.md). A Portuguese version is in [manual.pt.md](manual.pt.md).

## What it does and how it works
A keyboard shortcut turns on the edit mode of the open page, including its frames, and allows typing directly into the text. Changes exist only in the browser and are lost when the page is reloaded.

**Privacy.** It only acts on the active page (the `activeTab` permission) and stores nothing. Nothing is read or sent. The only network request is the update check, which sends no token or cookies. No analytics, no content scripts.

## Install

1. Download `almighty-web-edit-opera.zip` (Opera) or `almighty-web-edit-chrome.zip` (Chrome) from the [latest release](https://github.com/pmsnascimento/almighty-web-edit/releases/latest) and unzip it to a permanent folder.
2. Open `opera://extensions` or `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select that folder.

## How to use

1. Open the page to be changed.
2. Click the Web Edit icon or press the shortcut. A blue `ON` badge shows that editing is on.
3. Click in the text and type. Same-origin iframes switch together with the page.
4. Click the icon or press the shortcut again to turn editing off. Reload the page to get the original back.

The suggested shortcut is **Alt+Shift+E**. If it is not set (another extension may use it), set one at `chrome://extensions/shortcuts` (Opera: `opera://extensions/shortcuts`).

![Editing a headline on a demo page](screenshots/en/edit.png)

![The Status tab](screenshots/en/status.png)

## Settings

Right-click the toolbar icon and choose **Options**. Tabs: Status, Settings, Monitoring, About.
**Settings** has the theme and the monitoring switch, and shows the shortcut.
**Export settings** and **Import settings** use one JSON file.

![The Settings tab](screenshots/en/settings.png)

## Monitoring

The **Monitoring** tab has the log (level, file size, files to keep, retention, copy diagnostic info) and one chart of
resources with live, 1 h, 24 h and 7 d ranges. Its code is loaded only when the tab is opened.
The **Monitoring** switch (also on Settings) stops sampling and history writes; the history and the log are kept.

- Memory is the JavaScript memory of the open window only, not of the background worker.
- Disk used is the browser estimate of the stored data. Browsers provide extensions with no CPU or disk I/O figures.
- History is recorded after the tab is opened, while the window stays open.
- There is no log folder or config folder.

![The Monitoring tab](screenshots/en/monitoring.png)

## Language and updates

![The About tab](screenshots/en/about.png)

**About** has the language list, **Export English**, **Import language** and the update check.

The extension only checks for updates: nothing is downloaded or installed by itself, and no notification is shown.

- **When:** on first opening the **About** tab, with **Automatic check** on (the default), and with **Check now**. There is no background check.
- **What is sent:** one request to the public GitHub releases API (`api.github.com`), without token or cookies. As with any web request, GitHub sees the IP address.
- **Result:** a newer version is named in the tab, and **Get update** opens the releases page on GitHub. With no newer version, the button reads **Up to date**.
- **Switch off:** **About** > **Updates** > **Automatic check**. **Check now** keeps working.
- **To update:** download the new zip, replace the files in the same folder and reload the extension on the extensions page. Keeping the same folder keeps settings and data.

## Add a language

1. Open **About** and select **Export English**. The file `en.json` is saved.
2. Translate the texts, keeping every key and adding no other. Set `_code` (such as `fr` or `x-mine`) and `_name`
   (the name shown in the list).
3. Select **Import language** and pick the file (JSON, up to 1 MB). The language is selected and kept in the storage
   of the extension. A new code adds a language. The file name is free; a file without `_code` is named after the code,
   such as `fr.json`.

Translations can be sent through Issues.

## Report a problem

**About** has **Report a problem**. The preview is exactly what leaves: addresses, paths, e-mail addresses, keys and similar
data are removed. **Save as zip** downloads it, **Copy** copies it, and **Open issue** opens a new
issue with type and description filled in; attach the zip there. After an unexpected error, the next start shows the form once.

No data is collected or sent without an explicit click: no telemetry, no background or automatic upload. The exceptions are
those configured by the user and the update check, which can be switched off.

**Logs** takes the last session (since the browser started), the last 24 hours (default) or the last 7 days, up to 2 MB of log text. **Add file**
attaches screenshots or other files chosen by hand (at most 5 files and 10 MB in total; unsafe names are refused). Their names are cleaned, but
their content is **not redacted**; they go only into the zip.

![The Report a problem form](screenshots/en/report.png)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
