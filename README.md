# .MD this page

> Turn any webpage into clean, LLM-ready Markdown in one click.
> Strip the browser, keep the structure, then copy or download instantly.

![MD this page screenshot](screenshot.png)

<div align="center">
  <a href="https://chromewebstore.google.com/detail/md-this-page/banfcmclfmmlbkhionmemhibbjedhikm">
    <img src="https://raw.githubusercontent.com/Ademking/BetterViewer/master/docs/download-chrome.svg">
  </a>
  <a href="https://addons.mozilla.org/en-US/firefox/addon/md-this-page/">
    <img src="https://raw.githubusercontent.com/Ademking/BetterViewer/master/docs/firefox.svg">
  </a>
</div>

<br/>

<div align="center">
  <img src="https://img.shields.io/github/release/Ademking/MD-This-Page?style=for-the-badge&sort=semver">
  <img src="https://img.shields.io/github/stars/Ademking/MD-This-Page?style=for-the-badge&sort=semver">
  <img src="https://img.shields.io/chrome-web-store/rating/banfcmclfmmlbkhionmemhibbjedhikm?style=for-the-badge">
</div>

## Table of contents

- [How it works](#how-it-works)
- [Why Markdown (and why it matters for LLMs)](#why-markdown-and-why-it-matters-for-llms)
- [Features](#features)
- [Try it out](#try-it-out)
- [Install from source (load unpacked)](#install-from-source-load-unpacked)
- [Development](#development)
- [Make it your own](#make-it-your-own)
- [Ideas to improve](#ideas-to-improve)
- [Built with](#built-with)
- [License](#license)
- [Credits](#credits)

## How it works

1. Open any webpage.
2. Right-click → ".MD this page" (or press `Alt+M`).
3. Get clean Markdown instantly.

## Why Markdown (and why it matters for LLMs)

Modern LLMs perform significantly better when content is provided in clean, structured Markdown instead of raw HTML or cluttered webpage data.

HTML pages include navigation bars, scripts, ads, and deeply nested DOM structures that add noise and consume context window without adding meaning. This extension solves that by converting pages into a simplified, structured format that is easier to process and reason about.

**Benefits for LLM workflows:**

- **Less noise, more signal:** Removes ads, UI elements, and boilerplate content that distract from the main text.
- **Better structure understanding:** Headings, lists, and sections are preserved in a format LLMs naturally interpret well.
- **Token efficiency:** Markdown is significantly more compact than HTML, helping fit more useful content into limited context windows.
- **Improved reasoning quality:** Clean hierarchical formatting makes it easier for models to summarize, extract, and answer questions accurately.
- **Reliable parsing:** Unlike raw HTML, Markdown avoids deeply nested or inconsistent DOM structures that can confuse extraction pipelines.

**In short:** this extension turns "web pages" into "LLM-ready documents."

## Features

- **One-click conversion:** Use the context menu (right-click) or the keyboard shortcut (`Alt+M`) to instantly convert the current page.
- **Smart extraction:** Powered by Mozilla's Readability library to isolate the main content and ignore ads, navbars, and unnecessary elements.
- **Dedicated preview tab:** Opens a clean interface where you can view and refine the extracted Markdown.
- **Customizable output:** Toggle various elements to tailor the Markdown to your needs:
  - Remove/keep images
  - Remove/keep links
  - Show/hide metadata (title, author, date)
  - Show/hide source URL
  - Generate a document structure / page map
- **Export options:**
  - Copy to clipboard
  - Download as a `.md` file
  - Copy as a prompt (useful for AI workflows)

## Try it out

<table align="center">
  <tr>
    <td align="center">
      <a href="https://chromewebstore.google.com/detail/md-this-page/banfcmclfmmlbkhionmemhibbjedhikm">
        <img src="https://raw.githubusercontent.com/Ademking/BetterViewer/master/docs/download-chrome.svg">
      </a>
    </td>
    <td align="center">
      <a href="https://addons.mozilla.org/en-US/firefox/addon/md-this-page/">
        <img src="https://raw.githubusercontent.com/Ademking/BetterViewer/master/docs/firefox.svg">
      </a>
    </td>
  </tr>
</table>

Or grab a packaged build from the [releases page](https://github.com/Ademking/MD-This-Page/releases), or build from source (instructions below). Once installed, right-click any webpage and select ".MD this page" to see the magic happen.

<img width="1919" height="1046" alt="Preview tab UI" src="https://github.com/user-attachments/assets/73351a35-bdd2-478d-8b5e-d57bdf9de12f" />

## Install from source (load unpacked)

This extension is built with [Plasmo](https://docs.plasmo.com/) and React. The steps below produce a local build you can side-load into Chrome (and Chromium-based browsers) or Firefox without going through any web store.

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- [pnpm](https://pnpm.io/) — `npm` and `yarn` work too, but pnpm is what `pnpm-lock.yaml` is pinned against

### 1. Clone & install

```bash
git clone https://github.com/Ademking/MD-This-Page.git
cd MD-This-Page
pnpm install
```

### 2. Build

Pick the target you want:

```bash
pnpm build           # Chrome / Edge / Brave (build/chrome-mv3-prod)
pnpm build:firefox   # Firefox            (build/firefox-mv3-prod)
pnpm build:all       # Both at once
```

### 3. Load in Chrome / Edge / Brave

1. Open `chrome://extensions` (`edge://extensions` on Edge, `brave://extensions` on Brave).
2. Toggle **Developer mode** (top-right).
3. Click **Load unpacked**.
4. Select the `build/chrome-mv3-prod` folder.

The ".MD this page" context-menu entry and the `Alt+M` shortcut should now be active.

### 4. Load in Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `build/firefox-mv3-prod/manifest.json`.

Note: Firefox removes temporary add-ons on restart. For a persistent install, sign the build through [AMO](https://addons.mozilla.org/) or use Firefox Developer Edition / Nightly with `xpinstall.signatures.required` set to `false`.

## Development

For an iterative dev loop with hot reload:

```bash
pnpm dev           # Chrome target → build/chrome-mv3-dev
pnpm dev:firefox   # Firefox target → build/firefox-mv3-dev
```

Then load the matching `*-dev` folder using the same "load unpacked" / "load temporary add-on" steps as above. Plasmo will rebuild on save; reload the extension in your browser to pick up changes.

## Make it your own

If you want to fork this and ship it as your own extension, update these in addition to the code:

- **Name & description** in `package.json` (`displayName`, `description`, `version`).
- **Icons** in `assets/` (`icon.png`, `icon.svg`, `icon.development.png`).
- **Firefox add-on ID** in `package.json` under `manifest.browser_specific_settings.gecko.id`.
- **Keyboard shortcut** in `package.json` under `manifest.commands` if you want something other than `Alt+M`.
- **Store badges & links** at the top of this README — point them at your own listings (or remove them).

## Ideas to improve

A short backlog if you want to extend this fork:

- An options page that persists default toggles (images, links, metadata) via `chrome.storage`.
- A user-visible error in the preview tab when Defuddle fails to extract content (`content.ts` currently only logs a warning).
- Per-domain custom Turndown rules.
- Light/dark theme toggle in the preview tab (`tabs/markdown.tsx`).
- Batch export of multiple open tabs into a single Markdown bundle.

## Built with

- [Plasmo](https://plasmo.com/) — browser extension framework
- [React](https://reactjs.org/) — UI library
- [Tailwind CSS](https://tailwindcss.com/) — styling
- [@mozilla/readability](https://github.com/mozilla/readability) — content extraction
- [Turndown](https://github.com/mixmark-io/turndown) — HTML → Markdown conversion

## License

MIT License

## Credits

Adem Kouki — [GitHub](https://github.com/Ademking)
