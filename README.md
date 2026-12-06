# MacFox Crisp

**So fresh and so clean –
the design-obsessed Mac user's dream.**

A minimal, Safari-inspired theme for Firefox on macOS, which still keeps tabs at the top of the window. A compact header, proper spacing and alignment and corner radius perfection. Design nerds rejoice!

> **Built on [macFox-theme](https://github.com/d0sse/macFox-theme) by d0sse**,
> thank you! d0sse's files are included unmodified; everything MacFox Crisp
> changes lives in its own folder on top.

> **Only tested on macOS** (Firefox 153, macOS 15). It uses macOS-specific
> behaviour and has not been tried on other systems.

<p align="center">
  <img src="screenshots/macfox-crisp.png" alt="MacFox Crisp: light and dark, at rest and with the address bar active" width="100%">
</p>

## Install

To start using MacFox Crisp, follow these steps:

### 1. Preferences

1. Go to the following url address `about:config`.
2. Ensure the following properties are set to `true` (create them as *Boolean*
   if they do not exist yet):

    ```text
    toolkit.legacyUserProfileCustomizations.stylesheets
    svg.context-properties.content.enabled
    browser.theme.native-theme
    ```

### 2. Install the theme

Install the theme using **either** the quick script (recommended) or the manual
steps below. This repository **is** the `chrome` folder Firefox reads: the two
loaders `userChrome.css` / `userContent.css` at the top, `macfox/` with the
upstream theme and `crisp/` with MacFox Crisp's changes.

#### Option A: Install script (recommended)

1. Clone the repo anywhere and run the installer:

    ```bash
    git clone https://github.com/hthomee/firefox-theme-macfox-crisp.git
    cd firefox-theme-macfox-crisp
    ./install.sh
    ```

    The script auto-detects your default Firefox profile and copies the
    theme's files into its `chrome` folder. An existing `chrome` folder of
    your own is backed up first as `chrome.backup-<date>`; an existing
    MacFox Crisp install is simply updated. To target a specific profile,
    pass its path: `./install.sh /path/to/profile`.

2. Fully restart Firefox (`Cmd+Q`, then reopen) to apply changes.

To update later, run this in the cloned folder and restart Firefox again:

```bash
git pull && ./install.sh
```

#### Option B: Manual

1. Go to the following url address `about:support`.
2. Find "Profile Folder" section in the "Application Basics" list and copy the
   path (defined below as `$path`).
3. Open `terminal.app` and type:

    ```bash
    cd $path
    ```

4. If you already have a `chrome` folder, move it out of the way:

    ```bash
    mv chrome chrome.backup
    ```

5. Type in the following command:

    ```bash
    git clone https://github.com/hthomee/firefox-theme-macfox-crisp.git chrome
    ```

    No git? Download the repository as a ZIP, rename the unpacked folder to
    `chrome` and put it into the profile folder.

6. Fully restart Firefox (`Cmd+Q`, then reopen) to apply changes.

### Custom window corner radius

The tab strip keeps its last tab and the "+" button concentric with the
window's top-right corner. Firefox cannot tell the theme the corner radius, so
the theme assumes macOS's default (10px before Tahoe, 20px from Tahoe on). If
you changed it, for example with

```bash
defaults write -g NSConvolutionOverride1 -float 10
```

run `./install.sh` again: it reads the value and writes it to
`crisp/system.css`. With a manual install, create that file yourself:

```css
:root { --window-corner-radius: 10px; }
```

### Uninstall

Remove the `chrome` folder (or put your `chrome.backup` back) and restart.

## Credits and license

MacFox Crisp is built on top of
[macFox-theme](https://github.com/d0sse/macFox-theme) by **d0sse**, whose files
it ships unmodified in `macfox/`. The outline
shield shape comes from the
[WhiteSur Firefox theme](https://github.com/AdamXweb/WhiteSurFirefoxThemeMacOS)
by AdamXweb. Safari was the reference for the proportions; this project is not
affiliated with Apple or Mozilla.

MIT License, see [LICENSE](LICENSE).
