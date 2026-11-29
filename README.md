# Figma Bridge — Browser ↔ Figma

Figma Bridge is a local-first tool for moving visual work between browser documents and Figma. It preserves editable geometry when the source supports it and offers raster capture when fidelity requires it.

[Architecture decision](docs/adr/001-editability-and-fidelity.md) · [Acceptance workflows](https://github.com/neustackdesign/figma-bridge/actions)

## Architecture

```mermaid
flowchart LR
  A[HTML or rendered DOM] --> B[DOM conversion]
  C[PDF] --> D[Vector and text reconstruction]
  D --> B
  B --> E[Editable Figma layers]
  D -->|Fallback| F[Raster output]
  G[Live browser tab] --> H[Local browser capture]
  H --> F
  I[Figma frames] --> J[Local Figma plugin]
  J --> K[Static HTML]
```

**What works:** supported DOM and PDF primitives can become editable layers; the companion captures rendered browser content; the plugin exports Figma geometry to static HTML.

**Current limits:** Canvas/WebGL capture is raster, PDF does not preserve authoring semantics, and static HTML export does not reproduce prototype logic. Native Figma paste and complex visual comparisons still need manual acceptance.

## What runs where

Figma Bridge has **three connected components**:

1. **Browser app** — HTML / SVG / website / PDF → Figma **or** standalone HTML, PNG, JPG and PDF.
2. **Figma development plugin** — Figma → standalone HTML.
3. **Chrome/Edge companion** — real live-tab captures (PNG/JPG/MP4/GIF), especially for GSAP/Canvas/WebGL.

You do **not** need the Figma plugin to import HTML into Figma.

## Run the browser app locally

From the repo folder:

```bash
cd ~/Code/figma-bridge
npm install
npm run build
npx vercel dev
```

The first run may ask which Vercel project to use. Choose **Create a new project in this team**, name it `figma-bridge`, and accept the current directory/default settings.

Wait until the terminal says the dev server is ready, then open:

```text
http://localhost:3000
```

Keep the Terminal process running while you use the app.

### Browser → Figma

At `http://localhost:3000`:

- **HTML file** → choose/drop a `.html` file.
- **Paste HTML / SVG** → paste markup and render it.
- **Website URL** → fetch public server HTML and export it as a static standalone page or Figma layers. It cannot execute third-party website scripts. For live, JS-rendered, GSAP or scroll-reveal states, use the bookmarklet for editable DOM layers; for Canvas/WebGL and visual fidelity, use the browser-native image exporter below.
- **PDF** → reconstructs each page from PDF vectors/text/images first; pages fall back to raster only when reconstruction cannot be completed safely.

When the preview says **Ready**:

1. Click **Copy to Figma**.
2. Switch to any Figma design file/page.
3. Paste with `⌘V` / `Ctrl+V`.

## Export directly from the Bridge web workspace

Once a source says **Ready**, choose a format in the top toolbar or use the four **Export** tiles in the right panel:

- **HTML:** downloads a single offline **static** file. Bridge embeds CSS, images and fonts (subject to 160 resources / 48 MB); rewrites relative URLs and removes scripts and inline event handlers. A missing required visual asset stops the export rather than quietly producing a broken file; invisible tracking beacons (for example, Facebook's 1×1 noscript PageView pixel) are removed without being fetched and reported as warnings. Links to other webpages may still navigate online.
- **PNG/JPG:** rasterises the same prepared snapshot of the full page, up to 16,384 px per side / 80 megapixels. If the page exceeds that limit, the app shows a clear error and recommends the Chrome companion.
- **PDF:** converts the static page capture into A4 pages. Text in this output is part of the image rather than a fully editable/selectable PDF text layer. When the source itself is an imported PDF, the **PDF** choice returns the **unaltered original PDF bytes**.
- **Figma:** **Copy to Figma** remains independent; its existing editable conversion and clipboard semantics are unchanged.

For JavaScript-backed uploaded HTML, the sandbox returns a snapshot of the rendered DOM and strips scripts from the exported file. For public website URLs, Bridge intentionally fetches **server HTML** without executing third-party scripts. For sites that rely on GSAP, client-side React rendering, Canvas or WebGL, open the real site and use the Chrome companion instead.

The same local-only pinned build now serves the browser conversion engine, image/PDF engines and PDF reconstruction assets from Bridge's own origin. No paid screenshot/rendering service or new account is needed. The existing SSRF-hardened proxy is only used to retrieve public CSS, fonts and image resources for bundling.

### Regression and acceptance

Run `npm install && npm run build`, then use the CI checks in `.github/workflows/web-export.yml`. They build the static app and extension, verify the prior Figma clipboard path, PDF/plugin exporter, motion capture and analytics assertions, then use real Chromium to download HTML/PNG/JPG/PDF, embed page assets, and exercise URL and PDF round-trips. A native Figma Desktop paste and complex GSAP/Canvas visual comparison still require manual acceptance.

Static HTML is inspected directly. Packaged HTML containing JavaScript is rendered first inside a sandboxed opaque-origin iframe, then the rendered DOM is converted. This supports packaged/browser artifacts that reconstruct themselves with JavaScript instead of exposing their final DOM in the source file.

Auto Layout is inferred by `@figit/dom-to-figma` for flex, grid, wrapping and block flow when the browser geometry can be reproduced exactly; otherwise that container falls back to absolute positioning.

The browser conversion engine is the MIT-licensed [`@figit/dom-to-figma`](https://github.com/figitdesign/web-to-figma) package rather than a Neustack reimplementation.

### Web URL import and dynamic-page safety (v0.3.6)

The **Website URL** tab fetches public **server HTML**, not a live browser session. It now recovers explicit AOS/scroll-reveal markers in its static preview, checks whether meaningful main content is visible, and refuses to label blank JavaScript-dependent page shells "Ready." Response and timeout errors distinguish API failures from script-dependent content. A successful import is labelled **Static preview**; the companion's **Editable → Download rendered HTML** remains the preferred path for heavily dynamic websites.

The Chrome companion now bounds its gradual pre-scroll to 45 seconds and reports a partial-capture warning instead of silently sweeping very long/infinite pages indefinitely. Original site scroll positions are restored even when preparation ends early. These safeguards are not a guarantee of pixel-perfect capture of complex WebGL, 3D, Lottie or asynchronous content.

### Preserving animated section geometry (v0.3.5)

Live-page HTML capture records the widest **actually visible** state of scroll-animated containers during the gradual sweep. If a content section later contracts to zero width, the snapshot restores that previously observed geometry instead of exporting an empty panel. It never guesses an unseen size: any unresolved collapsed sections are reported as needing PNG/scene capture. This specifically covers the collapsed width state observed in the uploaded Chowdeck HTML's "What's on Deck?" section. Existing static import/export paths remain unchanged.

### Gradual scroll preparation (v0.3.3)

Chowdeck-like pages need the page to **actually visit and dwell on every section** before snapshots. Bridge now uses a progressive, overlapping page warm-up for full-page images and eight scene frames. Editable HTML capture also dwells at each step, rechecks late-mounted reveal nodes, and waits for triggered images. The source page scroll position is restored after capture. Capture does not guarantee remote API responses will succeed; any visible unresolved skeleton/loading placeholders are reported rather than represented as finished content. **Reload the unpacked Chrome extension** after upgrading. The plain **Website URL** input still retrieves static server HTML and will not execute the live website's JavaScript; use the companion for hydrated pages.

## Capture JavaScript-rendered pages for editable Figma import

For pages such as Chowdeck that render content after load or use scroll-triggered reveals, use the Chrome companion's **Editable live-page capture → Download rendered HTML for Figma** action:

1. Open the actual website in Chrome or Edge.
2. Open Bridge's browser companion. Leave **Reveal lazy and scroll-triggered content first** enabled.
3. Click **Download rendered HTML for Figma**. The companion sweeps the page, observes visible reveal states, captures accessible Canvas pixels as inline images, then restores the original scroll position.
4. Open the downloaded `.html` in Bridge's **HTML file** tab, then **Copy to Figma**.

This is a **static, editable snapshot**, not a runnable clone. Text and DOM/SVG content remain convertible; Canvas/video become raster images where browser security permits. Protected or WebGL canvases, dynamic maps and interaction logic may still need the separate PNG/scene/video capture workflows. The capture runs in the active browser tab and downloads locally; it removes scripts and form values before saving.

The main workspace now uses compact, system-sans design-tool typography and denser controls. Its import/export semantics are unchanged.

### Updating the Chrome companion (and diagnosing an outdated popup)

The Bridge web workspace at `https://bridge.neustackstudio.com/` deploys from Vercel. **You do not need to pull the repo locally to update that website.**

The unpacked Chrome companion is different: it runs the files Chrome originally loaded from disk. `git pull` only updates that companion if Chrome points to the **same local `extension/` folder**.

1. In Terminal, open your `figma-bridge` checkout and run `git pull --ff-only`. Verify the version in `extension/manifest.json`.
2. Go to `chrome://extensions` → Developer mode. Find **Figma Bridge — Capture** and inspect its loaded folder/extension ID. If the active extension points to another directory or an older downloaded ZIP, stop using that copy.
3. Use **Load unpacked** and select the `extension/` folder inside the updated checkout (not the repository root, `dist/`, or an older copy).
4. The new popup header reads **Bridge v0.3.4**. It has **Editable**, **Images**, and **Motion** tabs. If you still see a large “Figma Bridge” heading and a long list of sections, Chrome is running the old popup.
5. Do not confuse the separate Figma development plugin with the Chrome capture companion; they have different manifests.

Bridge keeps browser permission dialogs and native accessible form semantics where required. The app and companion interfaces themselves have custom styling and controls.

## Record scroll and animation journeys as MP4 or GIF

The same local [browser companion](./extension/) now includes three video workflows: **Guided full-page scroll**, **Fixed viewport / loop**, and **Manual interactions**. It captures the actual Chrome tab video stream (including animations and Canvas/WebGL) and exports local H.264 MP4 or animated GIF.

- MP4: up to 1080p, 24fps and 60 seconds, silent.
- GIF: up to 560px, 8fps and 30 seconds.
- Chrome 116+; no remote rendering server or billable infrastructure.
- Use the [latest successful CI build](https://github.com/neustackdesign/figma-bridge/actions/workflows/motion-capture.yml) to install the packaged extension, or run `npm install && npm run build:extension` locally before loading `extension/`.

This records the viewport moving through a site over time, not a static tall screenshot. Hover and click-triggered animations require Manual interactions mode. Chrome's tab capture and H.264 encoding support vary by browser/platform; the CI suite validates logic and bundling but is not a substitute for visual tests against a site.

## Full-page PNG / JPG from animated live websites

Bridge also includes a browser-native [Chrome / Edge extension](./extension/) for full-height screenshots. Use this when you need the **actual rendered pixels** of GSAP/ScrollTrigger, smooth-scrolling, video, Canvas, WebGL or otherwise heavily animated websites.

1. Download/clone this repository and open `chrome://extensions` (Edge: `edge://extensions`).
2. Turn on Developer mode, choose **Load unpacked**, and select the `extension/` directory.
3. Visit the source website directly, then use the **Figma Bridge — Full-page Capture** toolbar action.
4. Choose **Export PNG** or **Export JPG**. Chrome downloads one stitched, full-height image.

The companion also offers **8 independent scene-frame PNGs** for pinned/transformed sections when a single stitched image would be misleading, plus a **Diagnose this website** view to reveal scroll locks, Lenis/ScrollSmoother, GSAP pins and Canvas. Guided video now defaults to trusted wheel scrolling instead of jumping scroll positions. The companion operates **locally**, uses the existing browser render output, has no server-side screenshot service, and releases its temporary debugger session after still-image capture. On single-viewport virtual-scroll experiences with GSAP and Canvas such as Heron, PNG/JPG capture saves a labelled sheet of visually distinct animation frames rather than attempting to stitch a non-existent long document. It does not produce editable Figma layers. Scroll-driven pinned elements/sticky headers can repeat in a stitched static image; DRM video and arbitrary locked scrollers remain limitations.

### Live-page editable Figma import

For editable DOM content, use **Copy live-page bookmarklet** in Bridge, install it as a browser bookmark, then run it on the site you are viewing. The bookmarklet scrolls to prime lazy content and reveal states, tries to coordinate GSAP/ScrollTrigger, and presents a **Copy to Figma** button after conversion. Click that button before pasting into Figma: the additional click is important because a long conversion expires the browser's clipboard user-activation permission.

The live-page bookmarklet still depends on the source website's content-security policy allowing the converter module, and Canvas/WebGL frames are not natively editable. The image exporter is the fidelity fallback for these sites.

## Install the Figma → HTML exporter

This is a **separate local development plugin**. It is only needed for the reverse direction.

The Figma companion now opens with an **Overview** that describes the entire Bridge suite, alongside Web → Figma, Capture and Figma → Web tabs. Only the native Figma → Web exporter runs inside the Figma sandbox; the other tabs take you to the browser app and Chrome extension. The plugin files already exist in the repo:

```text
~/Code/figma-bridge/plugin/manifest.json
~/Code/figma-bridge/plugin/code.js
~/Code/figma-bridge/plugin/ui.html
```

In **Figma Desktop**:

1. Plugins → Development → Import plugin from manifest…
2. Choose `~/Code/figma-bridge/plugin/manifest.json`.
3. Select one or more frames/layers.
4. Run **Figma Bridge — Export HTML** from Development plugins.
5. Use the **Overview** to discover Bridge capabilities, or select **Figma → Web** and click **Export selected layers**.

`http://localhost:3000/plugin/` is only an installation/helper page for those files. It is not the main Figma Bridge app.

### Figma → HTML output

- Figma Auto Layout → CSS flex
- text → editable HTML text
- vectors → inline SVG
- solid fills, borders, radii and shadows → CSS
- image fills → embedded data URIs
- unsupported/complex node types → embedded PNG fallback
- multiple selected roots → stable side-by-side export without root-position collisions

No backend is required for Figma → HTML.

## The important constraint

“Pixel-perfect” and “semantically editable” are not the same problem.

HTML contains layout semantics, so browser → Figma can preserve editable text and infer native Auto Layout while verifying against measured browser geometry.

PDF is effectively a display list. It does not contain CSS flex/grid or Figma Auto Layout semantics. Figma Bridge now reconstructs vector drawing operations, PDF text and embedded imagery into editable browser geometry before handing the result to the Figma converter. That recovers editable primitives, not the original authoring semantics. Auto Layout still requires a separate geometry-inference stage.

Likewise, a generic Figma frame can be exported faithfully to HTML, but Figma prototype interactions are not web application logic. v0 exports the visual document, not application behaviour.

## Phase 2 candidates

- direct `.fig` / `.deck` ingest and inspection using MIT-licensed [`openfig-core`](https://github.com/OpenFig-org/openfig-core)
- PDF geometry-based grouping and Auto Layout inference after primitive reconstruction
- visual-diff verifier (browser screenshot ↔ Figma export)
- direct hybrid imports: editable DOM plus raster fallbacks for unsupported Canvas/WebGL regions
- CSS grid inference on Figma → HTML where frame geometry indicates grid rather than flex
- prototype/interactions → links, hover/pressed states and lightweight JS where mappings are deterministic

## Security

Script-backed local/pasted HTML is executed only in a sandboxed iframe without `allow-same-origin`, so it cannot access the parent Figma Bridge page or its storage. Public URL import does not execute fetched third-party scripts inside Figma Bridge; use the live-page bookmarklet for those cases.

The URL proxy rejects credential-bearing URLs, literal private/reserved IPv4 and IPv6 ranges, and hostnames that resolve to private/local addresses. Redirect targets are revalidated, response bodies are size-limited while streaming, and asset mode rejects non-image/non-font content. It is intentionally not a general-purpose fetch proxy.

## License note

Figma Bridge’s shell is Neustack code. Third-party dependencies keep their original licenses. `@figit/dom-to-figma` and `openfig-core` are MIT-licensed at the time this prototype was built.
