# Almighty Web Edit: store listing

## Summary

Change the text of any page in the browser, to see how it will look. Nothing is saved: a reload brings the page back.

## Description

Trying a new headline, seeing how a long name fits in a layout or fixing a typo before a screenshot is slow with developer tools. Web Edit turns the page into an editor with one click: click in the text and type.

Features

- A click on the toolbar icon turns editing on; another turns it off.
- Keyboard shortcut: Alt+Shift+E is suggested. If the browser does not set it, choose one on its extension shortcuts page.
- A blue ON badge shows that editing is active.
- Frames from the same site switch together with the page.
- English and European Portuguese. Other languages can be imported from a file.

Good to know

- Changes exist only in the browser and are gone after a reload.
- Frames from another site and internal browser pages cannot be edited.

Privacy

- Nothing runs on a page until the icon is clicked or the shortcut used.
- No analytics and no account.
- Settings, use counts and a log of fixed messages stay in the browser. Page addresses and page content are never kept.
- The only network request is the check for a new version. It asks the public GitHub releases API when the About tab is opened (it can be switched off) or with Check now, and sends no token or cookies. It only checks: nothing is downloaded or installed by itself. The switch is About > Updates > Automatic check.
- A problem report leaves only when sent by the user. Addresses, paths, e-mail addresses and keys are removed from its text and a preview is shown first. Attached files are not changed.

## Permissions justification

### activeTab

Gives access to the current tab only after a click on the icon or use of the shortcut. No access to other tabs or sites.

### scripting

Switches editing on or off in that tab and in its frames from the same site.

## What's new

### 0.9.3

- Two quick clicks on the icon now turn editing on and then off.
- Damaged stored data no longer stops the status counts, the log or the problem report.
- The update check gives up after 10 seconds.
- The problem report also removes values written as senha or palavra-chave.

### 0.9.2

- The keyboard shortcut is described as suggested: the browser may leave it unset.
- The European Portuguese texts use impersonal wording.

### 0.9.1

- New Status tab with the current state, counters and summary tiles.
- Better number fields, with their own buttons, mouse wheel and arrow keys.
- Same size buttons, switches for on/off options and updated colours and tooltips.
- The About tab has one link to the other apps.
