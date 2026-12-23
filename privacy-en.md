---
title: Komirka — Privacy policy
---

# Komirka — Privacy policy

*Effective: 23 December 2026 · Applies to the Komirka Chrome extension, version 1.0.0 and later (site icons from the network and the bookmarks bar: version 1.2.0 and later; the Drawer and tab group colours: version 1.4.0 and later; the feedback and uninstall pages: version 1.5.0 and later).*
*[Українською](privacy-uk.md)*

Komirka replaces Chrome's New Tab page with a shortcut grid and can archive your open tabs into
bookmarks on a schedule. It has **no servers, no accounts, no analytics and no ads**. The developer
never receives your shortcuts, tabs, bookmarks or browsing data, only what you choose to write in a feedback form.

## What stays in your browser

All of this is stored only by Chrome itself, on your device or in your own Chrome sync:

| What | Where | Why |
|---|---|---|
| Your shortcuts and the sites in your Drawer (address, title, position), grid size, background, archive retention and display settings, the name for the greeting if you enter one, the colours of archived tab groups (by day, device and group name) | `chrome.storage.sync` — your Chrome profile; Chrome syncs it to your other devices if Chrome sync is on | To show the same New Tab on all your devices, and to reopen an archived tab group in its colour |
| The time Komirka first ran on your account | `chrome.storage.sync` | Early access: installs from before its end keep Pro 3 more months |
| Archive settings of this device (on/off, schedule, device name), the archive folder id, scheduler state, photo rotation state, whether the bookmarks bar is on | `chrome.storage.local` — this device only | To run the archive, the background and the bookmarks bar on this device |
| For each site on your grid or in your Drawer: where its sharp icon was found (the site itself, Google, or none) | `chrome.storage.local` — this device only | So the icon is not looked up again on every New Tab |
| Up to 3 background photos | IndexedDB of the extension — this device only | So the New Tab never shows a blank background |
| Archived tabs (page title and address) | Your Chrome bookmarks, in the archive folder the extension creates | This is the tab archive; you can see and delete these bookmarks in Chrome at any time |

**Tab archive.** Only when you turn the archive on, Komirka asks for permission to read your open tabs
(address, title, tab group and its colour, last-used time) and to manage bookmarks. It uses them only to save tabs
into its own bookmark folder and close them. It never reads page contents and never touches bookmarks
outside its own folder. Turning the archive off gives these permissions back.

**Import from bookmarks.** When you press "Import from bookmarks", Komirka asks for permission to read your
bookmarks (unless the archive already has it). It shows your bookmark folders so you can pick sites, and copies
the address and title of the ones you pick into your shortcuts (or into the Drawer). It never changes or sends your bookmarks, and
gives the permission back when you close the import (unless the archive uses it).

**Bookmarks bar.** If you turn on "Bookmarks bar" in the settings, Komirka asks for permission to read your
bookmarks (unless the archive or the import already has it) and shows Chrome's bookmarks bar folder at the top of
the New Tab. It never changes or sends your bookmarks. Turning the bar off gives the permission back (unless the
archive uses it).

**Opening a colour group.** "Open all in group" opens the group's shortcuts as one Chrome tab group with its name
and colour. To name and colour it, Komirka asks for permission to manage tab groups (unless the archive already has
it). It only creates that group; it does not read your other tabs or groups.

**Toolbar button.** When you click the Komirka button, it reads the address and title of the current tab
only, so you can add it to your New Tab or your Drawer.

**Small site icons** (in the archive list, the bookmarks bar, the toolbar button) come from Chrome's own local icon
cache; no request is made for them. The ready sets of the Drawer are the exception, see below.

## What leaves your browser

Only these requests:

**Site icons on the grid — the site itself, then Google** (from version 1.2.0). Chrome's own icon cache mostly holds
small, blurry icons, so for each site on your grid or in your Drawer Komirka loads a sharp icon: first `https://<site>/apple-touch-icon.png`
from the site itself, and only if it has none, Google's icon service (`www.google.com/s2/favicons`). Only the site's
address is sent (for example `github.com`), never the page, path or anything you typed, and without a referrer. The site
or Google sees your IP address, as with any image on the web. Sites that are not on the public internet (localhost,
IP addresses, names like `nas.local`) are never looked up. Once found, the icon is remembered on this device and loaded
from the browser cache. Google's privacy policy: <https://policies.google.com/privacy>.

**Icons in the ready sets of the Drawer — Google** (from version 1.4.0). When you unfold a ready set, Komirka asks the
same Google icon service for the icons of those sites in it that Chrome has no icon for. Only the sites' addresses from
the built-in list are sent, not what you tick. Google sees your IP address. Sets you do not unfold cause no requests.

**Background photos — Wikimedia Commons** (`commons.wikimedia.org`, images from `upload.wikimedia.org` / `thumb.wikimedia.org`).
Only while a photo background is selected, or when you click a photo preview in the settings. The
request asks for a random featured picture of the chosen topic. It contains no personal data; it
carries the extension name, its version and the address of this site, as Wikimedia asks of all apps.
Wikimedia's privacy policy: <https://foundation.wikimedia.org/wiki/Policy:Privacy_policy>.

**Feedback and uninstall pages — this site and Google Forms** (from version 1.5.0). "Report a bug or send feedback" in
the settings opens a page of this site, and so does the browser after you remove Komirka. Nothing about you, your
settings or your installation is added to the address. This site is hosted by GitHub, which sees your IP address, as any
website does. Each page links to a Google Form that you may fill in or ignore: no sign-in, no e-mail collection, the
contact field is optional. Your answers are stored by Google and read by the developer. GitHub's privacy statement:
<https://docs.github.com/site-policy/privacy-policies/github-privacy-statement>.

**Early access: no purchases, no licence checks.** Komirka is in early access: all features are included,
there is nothing to buy inside the extension, and it makes no licence checks and no requests to any payment
service. Before paid Pro launches, this policy will be updated to say which payment service is used and what
it receives; that version will be announced at least 2 weeks ahead.

Your Chrome sync data (shortcuts, settings, bookmarks) is handled by Google under
Google's privacy policy; Komirka does not run its own sync.

## What Komirka does not do

- No analytics, tracking, advertising or telemetry.
- No selling or sharing of data with anyone; data is not used for credit decisions.
- No reading of page contents.
- No remote code: everything the extension runs is inside the package you install.

## Deleting your data

- Delete a shortcut or the archive bookmarks from the New Tab page or from Chrome's bookmarks.
- Removing the extension deletes what it stored on that device (`chrome.storage` and IndexedDB). The
  archive bookmarks stay in your bookmarks until you delete them, so nothing you archived is lost.
- Synced data can be erased in your Google account: Chrome → Settings → You and Google → Sync →
  "Review your synced data" (or delete your shortcuts in Komirka before removing it).

## Changes and contact

If this policy changes, the new version is published on this page with a new date.
Questions: open an issue at <https://github.com/BogdanSkochynskyi/komirka/issues>.
