---
title: Komirka for Microsoft Edge — Privacy policy
---

# Komirka for Microsoft Edge — Privacy policy

*Effective: 23 December 2026 · Applies to the Komirka extension for Microsoft Edge, version 1.5.0 and later.*
*[Українською](privacy-edge-uk.md)*

Komirka replaces the New Tab page of Microsoft Edge with a shortcut grid and can archive your open tabs into
favorites on a schedule. It has **no servers, no accounts, no analytics and no ads**. The developer
never receives your shortcuts, tabs, favorites or browsing data, only what you choose to write in a feedback form.

Microsoft Edge says "favorites"; the texts inside Komirka call them "bookmarks". They are the same thing.

## What stays in your browser

All of this is stored only by Microsoft Edge itself, on your device or in your own Edge sync:

| What | Where | Why |
|---|---|---|
| Your shortcuts and the sites in your Drawer (address, title, position), grid size, background, archive retention and display settings, the name for the greeting if you enter one, the colours of archived tab groups (by day, device and group name) | The extension's synced storage — your Edge profile; Edge syncs it to your other devices if sync is on | To show the same New Tab on all your devices, and to reopen an archived tab group in its colour |
| The time Komirka first ran in your profile | The extension's synced storage | Early access: installs from before its end keep Pro 3 more months |
| Archive settings of this device (on/off, schedule, device name), the archive folder id, scheduler state, photo rotation state, whether the bookmarks bar is on | The extension's local storage — this device only | To run the archive, the background and the bookmarks bar on this device |
| For each site on your grid or in your Drawer: where its sharp icon was found (the site itself, Google, or none) | The extension's local storage — this device only | So the icon is not looked up again on every New Tab |
| Up to 3 background photos | IndexedDB of the extension — this device only | So the New Tab never shows a blank background |
| Archived tabs (page title and address) | Your Edge favorites, in the archive folder the extension creates | This is the tab archive; you can see and delete these favorites in Edge at any time |

**Tab archive.** Only when you turn the archive on, Komirka asks for permission to read your open tabs
(address, title, tab group and its colour, last-used time) and to manage favorites. It uses them only to save tabs
into its own favorites folder and close them. It never reads page contents and never touches favorites
outside its own folder. Turning the archive off gives these permissions back.

**Import from favorites.** When you press "Import from bookmarks", Komirka asks for permission to read your
favorites (unless the archive already has it). It shows your favorites folders so you can pick sites, and copies
the address and title of the ones you pick into your shortcuts (or into the Drawer). It never changes or sends your
favorites, and gives the permission back when you close the import (unless the archive uses it).

**Favorites bar.** If you turn on "Bookmarks bar" in the settings, Komirka asks for permission to read your
favorites (unless the archive or the import already has it) and shows the favorites bar folder of Edge at the top of
the New Tab. It never changes or sends your favorites. Turning the bar off gives the permission back (unless the
archive uses it).

**Opening a colour group.** "Open all in group" opens the group's shortcuts as one tab group with its name
and colour. To name and colour it, Komirka asks for permission to manage tab groups (unless the archive already has
it). It only creates that group; it does not read your other tabs or groups.

**Toolbar button.** When you click the Komirka button, it reads the address and title of the current tab
only, so you can add it to your New Tab or your Drawer.

**Small site icons** (in the archive list, the favorites bar, the toolbar button) come from the local icon cache of
Edge; no request is made for them. The ready sets of the Drawer are the exception, see below.

## What leaves your browser

Only these requests:

**Site icons on the grid — the site itself, then Google.** The icon cache of Edge mostly holds
small, blurry icons, so for each site on your grid or in your Drawer Komirka loads a sharp icon: first `https://<site>/apple-touch-icon.png`
from the site itself, and only if it has none, Google's icon service (`www.google.com/s2/favicons`). Only the site's
address is sent (for example `github.com`), never the page, path or anything you typed, and without a referrer. The site
or Google sees your IP address, as with any image on the web. Sites that are not on the public internet (localhost,
IP addresses, names like `nas.local`) are never looked up. Once found, the icon is remembered on this device and loaded
from the browser cache. Google's privacy policy: <https://policies.google.com/privacy>.

**Icons in the ready sets of the Drawer — Google.** When you unfold a ready set, Komirka asks the
same Google icon service for the icons of those sites in it that Edge has no icon for. Only the sites' addresses from
the built-in list are sent, not what you tick. Google sees your IP address. Sets you do not unfold cause no requests.

**Background photos — Wikimedia Commons** (`commons.wikimedia.org`, images from `upload.wikimedia.org` / `thumb.wikimedia.org`).
Only while a photo background is selected, or when you click a photo preview in the settings. The
request asks for a random featured picture of the chosen topic. It contains no personal data; it
carries the extension name, its version and the address of this site, as Wikimedia asks of all apps.
Wikimedia's privacy policy: <https://foundation.wikimedia.org/wiki/Policy:Privacy_policy>.

**Feedback and uninstall pages — this site and Google Forms.** "Report a bug or send feedback" in
the settings opens a page of this site, and so does the browser after you remove Komirka. Nothing about you, your
settings or your installation is added to the address. This site is hosted by GitHub, which sees your IP address, as any
website does. Each page links to a Google Form that you may fill in or ignore: no sign-in, no e-mail collection, the
contact field is optional. Your answers are stored by Google and read by the developer. GitHub's privacy statement:
<https://docs.github.com/site-policy/privacy-policies/github-privacy-statement>.

**Early access: no purchases, no licence checks.** Komirka is in early access: all features are included,
there is nothing to buy inside the extension, and it makes no licence checks and no requests to any payment
service. Before paid Pro launches, this policy will be updated to say which payment service is used and what
it receives; that version will be announced at least 2 weeks ahead.

If sync is on in Edge, Microsoft handles your synced data (shortcuts, settings, favorites) under the
Microsoft privacy statement: <https://privacy.microsoft.com/privacystatement>. Komirka does not run its own sync.

## What Komirka does not do

- No analytics, tracking, advertising or telemetry.
- No selling or sharing of data with anyone; data is not used for credit decisions.
- No reading of page contents.
- No remote code: everything the extension runs is inside the package you install.

## Deleting your data

- Delete a shortcut or the archived pages from the New Tab page or from the favorites of Edge.
- Removing the extension deletes what it stored on that device (its storage and IndexedDB). The
  archived pages stay in your favorites until you delete them, so nothing you archived is lost.
- Synced data: delete your shortcuts in Komirka before removing it, or erase all synced data of your profile with
  "Reset sync" in the sync settings of Edge (this affects everything Edge syncs, not only Komirka).

## Changes and contact

If this policy changes, the new version is published on this page with a new date.
Questions: open an issue at <https://github.com/BogdanSkochynskyi/komirka/issues>.
