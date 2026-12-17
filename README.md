# React + Tailwind Chrome Extension Template

Build a Manifest V3 extension with a React 19 popup and a Tailwind CSS v4 overlay. The build automatically bundles each `src/content-scripts/<name>/index.tsx` and registers it in the manifest.

![The sample popup opens above a local test page. The Close button dismisses the injected overlay, which returns when the page reloads.](docs/extension-demo.gif)

*The demo uses Chromium captures of the popup and overlay on a local test page, with an illustrated browser frame.*

## Try it in Chrome

[Use this template](https://github.com/dougwithseismic/react-tailwind-chrome-extension-template/generate) to start your own repository, or clone the example with Git. You'll need Node.js and pnpm.

```bash
git clone https://github.com/dougwithseismic/react-tailwind-chrome-extension-template.git my-extension
cd my-extension
pnpm install
pnpm build
```

1. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and select the `dist` folder inside your project.
2. Open or refresh a regular web page, such as [example.com](https://example.com/). Click **Close** to dismiss the overlay. Refresh the page to bring it back.
3. Open Chrome's **Extensions** menu and select **chrome-extension-template** to see the popup.

## Make it yours

- **Popup** — Edit `src/scripts/popup/Popup.tsx`. For a popup-only extension, remove the sample `src/content-scripts/` folder and rebuild.
- **Overlay** — Edit `src/content-scripts/main/App.tsx`. The sample matches `<all_urls>` by default. To limit it to specific sites, change `matches` in `src/content-scripts/main/config.json` before building.
- **Extension details** — Set `name`, `description` and `version` in `package.json`. For more control, edit `src/manifest.ts`.

## Development

Run `pnpm dev` to watch the popup, options page, install page, service worker and content scripts. After a rebuild, reload the extension in `chrome://extensions` and refresh any pages running your content scripts.

Run `pnpm build` for a production build in `dist/`.

## Stack

- **React 19** — uses the `react-jsx` transform (no `import React` needed)
- **Tailwind CSS v4** — CSS-first config via `@theme`, Vite plugin
- **Vite 6** — fast builds, watch mode for dev
- **TypeScript 5.9** — strict mode, bundler resolution
- **pnpm** — fast, disk-efficient package manager
- **Manifest V3** — auto-generated from `src/manifest.ts`

## Project Structure

```
src/
├── content-scripts/       # Auto-discovered content scripts
│   └── main/              # Each folder = one content script
│       ├── index.tsx       # Entry point (required)
│       ├── App.tsx         # Your components
│       └── config.json     # { "matches": ["<all_urls>"] }
├── scripts/
│   ├── onInstalled/       # Sample welcome page
│   ├── options/           # Extension options page
│   ├── popup/             # Browser action popup
│   └── service-worker/    # Background service worker
├── styles/
│   └── index.css          # Tailwind v4 config + imports
├── utils/
│   └── browser.ts         # Chrome messaging helpers
├── assets/                # Extension icons
└── manifest.ts            # Auto-generates manifest.json
```

## Quick Reload Shortcut

The template includes a `Ctrl+Space` command to reload the extension during development. Set it up at `chrome://extensions/shortcuts`.

To disable it for production, remove the `commands` block from `src/manifest.ts` and the `chrome.commands` listener from the service worker.

## Debugging Content Scripts

Content scripts are bundled as IIFE builds. To debug your source `.tsx` files:

1. Run `pnpm dev` to build with inline sourcemaps.
2. Load or reload `dist/` in `chrome://extensions`, then refresh the page you want to debug.
3. Open DevTools (`F12`) on any page where the content script runs.
4. **Sources** → **Page** → find the source map tree for your content script. Your original `.tsx` files appear there with full breakpoint support.
5. Or just add `debugger` statements directly in your code.

For the **service worker**, go to `chrome://extensions` → click **"Inspect views: service worker"**.

## Content Scripts (Auto-Discovery)

Content scripts are auto-discovered from `src/content-scripts/`. Each subfolder with an `index.tsx` becomes a content script — no config files to edit, no build scripts to update.

Restart `pnpm dev` after adding or removing a script folder.

### Add a new content script

```bash
mkdir src/content-scripts/github
```

Create `src/content-scripts/github/index.tsx`:

```tsx
console.log('Running on GitHub!')
```

Optionally add `src/content-scripts/github/config.json` to control which sites it runs on:

```json
{ "matches": ["https://github.com/*"] }
```

If no `config.json` is provided, defaults to `<all_urls>`.

That's it. Run `pnpm build` — it's automatically built to `dist/js/content-github.js` and registered in the manifest.

## Customizing Tailwind

Tailwind v4 uses CSS-based configuration. Edit `src/styles/index.css` to add custom colors, fonts, and design tokens under `@theme`.

## License

ISC
