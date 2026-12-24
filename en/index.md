---
title: Parallel-Bridge-LocalLink User Guide
seo_title: Open UNC paths and file:// links from Edge / Chrome in File Explorer
tagline: Open file-share paths written on intranet pages in File Explorer with one click
description: Edge and Chrome block links to file shares (UNC paths and file:// links) on intranet pages. This free Windows app and browser extension opens them in File Explorer with one click. Everything stays on your network, with no logs or analytics.
lang: en
locale: en_US
alternate: /
image: /assets/img/og-en.png
store_links: true
---

[日本語]({{ '/' | relative_url }}) · [Privacy Policy]({{ '/en/privacy-policy' | relative_url }})

Your intranet wiki says `\\fileserver\share\report.xlsx`, but your browser refuses to open it.
**Parallel-Bridge-LocalLink** makes those paths clickable: one click opens them in File Explorer.

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/page-links.png' | relative_url }}" alt="Share paths on an intranet page turned into links" loading="lazy">
  <figcaption>On sites you enable, share paths become links</figcaption>
</figure>

- Everything stays between your PC and your own file server.
- No history, no logs, no ads, no analytics, no telemetry.
  → [Privacy Policy]({{ '/en/privacy-policy' | relative_url }})

## What you need

| Item | Requirement |
|---|---|
| OS | Windows 10 version 2004 or later, or Windows 11 (64-bit) |
| Browser | Microsoft Edge or Google Chrome |
| Parts | The Windows app **Parallel-Bridge-LocalLink** and the extension for your browser (**Parallel-Bridge for Edge** for Edge, **Parallel-Bridge for Chrome** for Chrome) |

The app alone can open `pbridge://` links, but you need the extension to use it on ordinary intranet pages.

## 1. Install

Install the app and the extension, using the buttons at the top of the page or the links below.
Pick the extension that matches your browser (both are the same extension).

### Windows app

Install [Parallel-Bridge-LocalLink](https://apps.microsoft.com/detail/9MZS24SFBKR9) from the Microsoft Store.

Windows then associates `pbridge://` links with the app. No extra setup is needed.

### Edge extension

Add [Parallel-Bridge for Edge](https://microsoftedge.microsoft.com/addons/detail/parallelbridge-for-edge/dmidfkmnkkedmhecpoamhlfmdjacciob) from the Edge Add-ons store.

### Chrome extension

Add [Parallel-Bridge for Chrome](https://chromewebstore.google.com/detail/jkpdfjipibgfpeehjgmcjpahmpfipkfl) from the Chrome Web Store.

In Chrome, pin the extension from the puzzle-piece icon on the toolbar so it is easy to find in the next step.

## 2. Enable it on the sites you use

The extension is **disabled on every site by default**.
It reads page content only on sites you have enabled.

1. Open an intranet page that contains share paths
2. Click the "Parallel-Bridge for Edge" toolbar icon ("Parallel-Bridge for Chrome" in Chrome)
3. Choose **"Enable on this site"**
4. Grant the site access when the browser asks

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/popup-enable.png' | relative_url }}" alt="Choosing “Enable on this site” from the toolbar icon" loading="lazy">
</figure>

Links to shared folders on that site now open with a click.

Paths that are **only written as plain text**, not as links, are not included at first.
To turn them into links too:

1. Choose "Open options" from the same icon
2. Under "Enabled sites", turn on **"Also link paths in page text"** for that site
3. Reload the intranet page

To stop, choose "Disable on this site" from the same icon.

## 3. Click a link

1. **The browser asks first** — Edge/Chrome shows a confirmation for opening Parallel-Bridge-LocalLink.
   "Always allow" applies **per site**, so other sites will ask again.
   Sites that start with `http://` don't offer "Always allow", so the browser asks every time.
2. **Parallel-Bridge-LocalLink asks next** — it shows the **full path** it is about to open and the
   origin the link claims to come from. Check it, then press "Open".
3. File Explorer opens with the item selected.

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/app-confirm.png' | relative_url }}" alt="Clicking a link shows a confirmation with the full path" loading="lazy">
  <figcaption>The Parallel-Bridge-LocalLink confirmation</figcaption>
</figure>

If you will use the same share (`\\server\share`) often, press **"Always allow this share"**
in the confirmation dialog to skip it next time.
See [Prompts and permissions at a glance](#rules) for what this covers.

### Click modifiers

| Action | Result |
|---|---|
| Click | Open the folder and select the item (recommended) |
| Shift + click | Open with the default app |
| Ctrl + click | Just copy the path |
| Right-click → "Parallel-Bridge for Edge" ("Parallel-Bridge for Chrome" in Chrome) | Choose any of the three from a menu |

If a path isn't a link, **select the text and right-click it**. This also works for paths that contain spaces.

You can change the default under "When you click a link" in the extension options.

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/click-action.png' | relative_url }}" alt="The “When you click a link” extension option" loading="lazy">
</figure>

## 4. Prompts and permissions at a glance {#rules}

A normal click **only shows the folder**, so it works for every type of file.
The file type matters only when you **open a file directly** (such as with Shift + click).

| Action | When the app asks | What "Always allow this share" covers |
|---|---|---|
| Show in folder | Every time, until you allow the share | Everything in that share |
| Copy the path | Every time, until you allow the share | Shared with "Show in folder" |
| Open directly | Every time, until you allow that file type in the share | Only files of the same type in that share |

For example, if you allow opening `.xlsx` files directly from `\\fileserver\share`,
the app still asks before opening a `.pdf` from that share, or an `.xlsx` from another share.

What you have allowed is listed under "Shares that open without asking" in the [app settings](#app-settings), where you can remove it at any time.

| Row in the list | Meaning |
|---|---|
| `\\fileserver\share` | Showing folders and copying paths |
| `\\fileserver\share\*.xlsx` | Opening `.xlsx` files directly |
| `\\fileserver\share\*.` | Opening items without an extension (usually folders) directly |

The browser's own confirmation is separate and appears per site.

### Files that are never opened directly {#blocked-types}

Whatever you have allowed, these types are not opened directly. The folder that contains them is shown instead.

| Kind | Extensions |
|---|---|
| Programs and scripts | `.exe` `.com` `.scr` `.pif` `.cpl` `.bat` `.cmd` `.ps1` `.psm1` `.ps1xml` `.vbs` `.vbe` `.js` `.jse` `.wsf` `.wsh` `.wsc` `.sct` `.hta` `.jar` `.jnlp` `.py` `.pyw` `.pyz` |
| Installers | `.msi` `.msp` `.mst` `.msix` `.msixbundle` `.appx` `.appxbundle` `.appinstaller` `.application` `.appref-ms` |
| Windows settings and administration | `.reg` `.inf` `.msc` `.chm` `.diagcab` `.settingcontent-ms` |
| Shortcuts and connections | `.lnk` `.url` `.rdp` `.library-ms` `.search-ms` `.searchconnector-ms` |
| Office add-ins | `.xll` `.wll` `.xla` `.xlam` `.ppam` |
| Disk images | `.iso` `.img` `.vhd` `.vhdx` |

Documents with macros, such as `.xlsm` and `.docm`, can be opened directly.
"Always allow" lets every document of that type in the share open without asking, so use it only for shares you trust.

### Servers that can be opened {#servers}

The app opens only servers that match one of the following. Anything else is stopped without a confirmation prompt.

- Names without a dot, such as `fileserver`
- Names ending in `.local` or `.lan`
- Names in the company domain your PC has joined
- Private IP addresses (`10.x.x.x`, `172.16.x.x` to `172.31.x.x`, `192.168.x.x`, `169.254.x.x`)

## 5. Settings

### Extension options

Toolbar icon → "Open options".
Reload any open pages for changes to take effect.

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/ext-options.png' | relative_url }}" alt="The extension options page" loading="lazy">
</figure>

| Setting | What it does |
|---|---|
| Enabled sites | The sites you allowed. You can revoke them here |
| Also link paths in page text | Turns plain `\\server\share` text into links too. Set per site (off by default). Paths with spaces are recognized when wrapped in quotes or 「」 |
| When you click a link | See the table above |
| Mark converted links | Makes converted links easy to spot |

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/auto-link.png' | relative_url }}" alt="The same page with “Also link paths in page text” off and on: plain paths in the text become links only when it is on" loading="lazy">
  <figcaption>With “Also link paths in page text” on, paths written in the text become links too</figcaption>
</figure>

### App settings {#app-settings}

Launch Parallel-Bridge-LocalLink from the Start menu to open its settings window.

| Setting | What it does |
|---|---|
| Shares that open without asking | What you allowed with "Always allow this share" ([how to read it](#rules)). Select a row to remove it |
| Try it | Enter a UNC path to see how it is validated and opened |
| Language | English / Japanese / Use Windows setting (takes effect on next start) |
| Open settings folder | Opens where the settings file is stored |

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/app-settings.png' | relative_url }}" alt="App settings: Try it, shares that open without asking, browser extension, and language" loading="lazy">
</figure>

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/app-test.png' | relative_url }}" alt="The “Try it” section of the app settings" loading="lazy">
  <figcaption>"Try it" shows whether a UNC path is accepted</figcaption>
</figure>

## 6. Troubleshooting

### Nothing happens when I click a link

- Check that the Windows app is installed (look for Parallel-Bridge-LocalLink in the Start menu).
- You may have blocked the browser confirmation earlier. Review the site's permissions
  from the icon at the left of the address bar.

### Paths on the page don't become links

- Make sure you pressed "Enable on this site" for that site.
- If the path is plain text rather than an `<a>` link, turn on
  "Also link paths in page text" for that site in the options.
- Reload pages that were already open before you enabled the site or changed a setting.

### Parallel-Bridge doesn't appear in the right-click menu

- Make sure you pressed "Enable on this site" for that site.
- The menu appears only when you right-click a link to a shared folder or text you have selected.
- It may not appear for links whose server name contains non-English characters.
  Click the link as usual, or select the path text and right-click it.

### "This server isn't on the allowed list"

For safety, Parallel-Bridge-LocalLink only reaches servers on your **local network**.
Links pointing to servers on the internet are not opened ([servers that can be opened](#servers)).

<figure class="shot">
  <img src="{{ '/assets/img/guide/en/app-blocked.png' | relative_url }}" alt="“Programs aren't opened directly” and “This link can't be opened” dialogs" loading="lazy">
</figure>

If this appears for a server inside your company, check whether the link uses a long name such as `files.example.com`.
Unless your PC has joined that domain, the app can't tell that the server is on your network.
Links that use a short name such as `\\files\share`, or a private IP address, will open.
Ask whoever maintains the page to change the link.

### "This path wasn't found" / "Couldn't reach the server"

Check the spelling of the path. If you are about to connect to the VPN, or the file is
available offline, you can continue with "Open anyway".

### "Couldn't open this item"

This appears, with the reason, when Windows could not open the file or folder.
Check the spelling of the path, your access to the shared folder, and whether an app that can open the file is installed.

### "Programs aren't opened directly"

Executables such as `.exe` or `.bat`, and files that can carry programs such as `.msc` or `.iso`, are never launched directly.
The folder that contains them is shown instead ([full list](#blocked-types)).

### The browser confirmation appears every time

That is how Edge and Chrome behave. "Always allow" applies **per site**, so a different site asks again.

Sites that start with `http://` don't offer "Always allow", so the browser asks every time.
If your intranet site is also available over `https://`, use that address to get the option.

## Support development

Parallel-Bridge is free. If you find it useful, please consider supporting its development.
Support is optional and doesn't change which features you can use.

- [GitHub Sponsors](https://github.com/sponsors/msmsrep)
- [Ko-fi](https://ko-fi.com/msmsrep)

## Contact

<small>Bugs and requests: [GitHub Issues](https://github.com/msmsrep/Parallel-Bridge/issues).</small>
