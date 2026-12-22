# OpenFlyover, from the inside

<a id="about"></a>
## How to use this handbook

This page is for the developer who maintains OpenFlyover. It explains how the code is organised, where each feature lives, and how to change, test and release it. It points to the other documents instead of repeating them.

#### If you know the web already

Skip [part 3](#mental-model). Read the [repository tour](#repo-tour), the [domains](#domains) and the [recipes](#recipes).

#### If you come from classic software

Read in order. Part 3 compares each web notion to one you know, then shows it in this repository.

#### If something is broken now

Go to [day-to-day](#day-to-day) (commands, failing tests, debugging) and to the [pitfalls](#pitfalls).

<a id="other-docs"></a>
### The other documents, and what each is for

<table class="wide"><thead><tr><th>Document</th><th>Use it for</th></tr></thead><tbody><tr><td><a href="Vision"><code>VISION.md</code></a></td><td>Who the project is for, its five promises, how a change is judged. A pull request says which promise it serves.</td></tr><tr><td><a href="Architecture"><code>ARCHITECTURE.md</code></a></td><td>The reference: conventions, every module with its exports, every design decision and formula. An index to ten files by domain in <code>docs/architecture/</code>, from about 200 to 900 lines each: open the domain, then search it. The paragraphs « Primitives » and « Styling » of <code>docs/architecture/interface.md</code> hold the rules of the interface layer.</td></tr><tr><td><a href="Project-format"><code>docs/project-format.md</code></a></td><td>The project file: container, fields, units, what each format version changed, the steps to change the format.</td></tr><tr><td><a href="How-it-works"><code>docs/how-it-works.html</code></a></td><td>A shorter introduction with pictures: what the app does, the layers, one track from start to finish.</td></tr><tr><td><a href="User-guide"><code>docs/user-guide.html</code></a>, <a href="https://openflyover.github.io/openflyover/docs/user-guide.fr.html"><code>user-guide.fr.html</code></a></td><td>What the screens do, for the person who uses the app. English and French only. <code>scripts/check-user-guides.mjs</code> (CI, <code>lint</code> job) fails when the two differ in sections, anchors or pictures.</td></tr><tr><td><a href="Home"><code>README.md</code></a></td><td>Quick start, documentation links, data sources and licences.</td></tr><tr><td><a href="Contributing"><code>CONTRIBUTING.md</code></a></td><td>Set-up notes and the conventions of a contribution.</td></tr><tr><td><a href="Changelog"><code>CHANGELOG.md</code></a></td><td>One section per version, newest first. Changes wait under « Unreleased » between releases.</td></tr><tr><td><a href="Self-hosting"><code>docs/self-hosting.md</code></a></td><td>Running your own copy of the website. Keep it in step with <code>BASE_PATH</code> in <code>vite.config.ts</code> and with the hosts of <code>terrain/sources.ts</code>, <code>osm/overpass.ts</code> and <code>weather/openMeteo.ts</code>.</td></tr><tr><td><a href="Benchmark"><code>docs/benchmark.md</code></a>, <a href="https://github.com/OpenFlyOver/openflyover/blob/master/bench"><code>bench/</code></a></td><td>The two reference projects of the export speed, how to measure them, the results of each version against the targets, and the problems the measurements found.</td></tr><tr><td><a href="Data-sources"><code>docs/sources.md</code></a></td><td>Each data source and how it was checked.</td></tr><tr><td><a href="Deploying"><code>docs/deploying.md</code></a>, <a href="Installers"><code>installers.md</code></a></td><td>Web hosting and desktop builds. Installer signing, updates and release.</td></tr><tr><td><a href="https://github.com/OpenFlyOver/openflyover/blob/master/docs/charter.md"><code>docs/charter.md</code></a></td><td>The « Atelier » charter of the interface: palette, fonts, tone.</td></tr></tbody></table>

**Conventions in this page**

- Paths are relative to the repository root.
- `name()` is a function, `Name` a type or a component.
- « Guillemets » quote labels of the French interface. French is the reference language of the app.
- Each part ends with a *Where to look* box (the files) and a *How to modify* box (the usual changes).

<a id="genesis"></a>
## What the app is made of

OpenFlyover makes a 3D flyover film from a GPX, FIT, IGC or KML track. The track is laid on real terrain covered with aerial photos. A virtual camera flies along it. The user edits the film on a timeline and exports a video, a still image or a poster.

Everything runs on the user's machine: no account, no API key, no paid service, no application server.

<a id="phases"></a>
### The feature areas, and where each lives

<table class="wide"><thead><tr><th>Area</th><th>What it does</th><th>Where it lives</th></tr></thead><tbody><tr><td>Viewer</td><td>Track import, statistics, coordinate maths, map tiles, the terrain engine, the track draped on the relief, the orbit camera, the main store, the sample track.</td><td><code>src/import/</code>, <code>src/geo/</code>, <code>src/terrain/</code>, <code>src/scene/TerrainLayer.tsx</code>, <code>TrackLines.tsx</code>, <code>CameraRig.tsx</code>, <code>src/state/store.ts</code>, <code>public/samples/</code></td></tr><tr><td>Flyover</td><td>The camera as a function of progress along the track, pacing, the sun at the recorded time, the camera audit.</td><td><code>src/flyover/</code> (<code>path.ts</code>, <code>camera.ts</code>, <code>filmCamera.ts</code>, <code>pacing.ts</code>, <code>sun.ts</code>, <code>filmAudit.ts</code>)</td></tr><tr><td>Atmosphere</td><td>Sky and haze (Takram libraries), terrain shadows, volumetric clouds and their shadows, water, snow, glaciers, forests, colour grading, lens effects (« Objectif »).</td><td><code>src/scene/</code> (<code>AtmosphereLayer.tsx</code>, <code>CloudsLayer.tsx</code>, <code>WaterLayer.tsx</code>, <code>grading.ts</code>, <code>lens.ts</code>)</td></tr><tr><td>Film, timeline, project</td><td>The film model, keyframes, the timeline editor, the 2D overlay, the project file, undo, presets.</td><td><code>src/film/</code>, <code>src/ui/</code> (the timeline files), <code>src/scene/usePacing.ts</code>, <code>src/overlay/</code>, <code>src/project/</code></td></tr><tr><td>Express path</td><td>« Mon film »: the mode « Débutant ». One tab and a playback bar replace the editor. A film is made at the first import.</td><td><code>src/ui/MyFilmPanel.tsx</code>, <code>PlaybackBar.tsx</code>, <code>uiMode.ts</code>, <code>src/film/autoFilm.ts</code>, <code>src/ui/autoFilm.ts</code></td></tr><tr><td>Video export</td><td>Frame-by-frame rendering, WebCodecs and mediabunny, direct write to disk, soundtrack, image sequence, stills, batch, render queue, resumable export.</td><td><code>src/export/</code>, <code>src/film/loudness.ts</code></td></tr><tr><td>Desktop and offline</td><td>The platform layer (browser or Tauri), the Rust shell, ffmpeg encoding, command-line rendering, offline tile packs, installers, the update check.</td><td><code>src/platform/</code>, <code>src-tauri/</code>, <code>src/offline/</code>, <code>.github/workflows/desktop.yml</code></td></tr><tr><td>Open data</td><td>Weather (Open-Meteo), OpenStreetMap landmarks, water and region, national aerial photos, Strava.</td><td><code>src/weather/</code>, <code>src/osm/</code>, <code>src/terrain/sources.ts</code>, <code>src/strava/</code></td></tr><tr><td>Extras</td><td>Poster, ghost race, several tracks, planned outing.</td><td><code>src/poster/</code>, <code>src/flyover/race.ts</code>, <code>sequence.ts</code>, <code>src/plan/</code></td></tr><tr><td>Mobile</td><td>Installable web app (manifest, service worker, share target), device budget, touch gestures, memory limits during export.</td><td><code>src/platform/webApp.ts</code>, <code>serviceWorker.js</code>, <code>src/core/deviceBudget.ts</code></td></tr><tr><td>Languages</td><td>French, English, Spanish, Italian and German, through an in-house <code>t()</code> function.</td><td><code>src/i18n/</code>, <code>src/ui/Flag.tsx</code></td></tr><tr><td>Interface</td><td>Tailwind CSS 4 and HeroUI 3 components, behind wrappers.</td><td><code>src/ui/theme.css</code>, <code>utilities.css</code>, <code>src/ui/primitives/</code></td></tr></tbody></table>

<a id="decisions"></a>
### Key decisions, and the reason the repository gives for each

Only reasons written in the code, the docs or the commit messages are listed.

<table class="wide"><thead><tr><th>Decision</th><th>Why (source)</th><th>Consequence for you</th></tr></thead><tbody><tr><td>100 % local, no application server</td><td>A server costs money, must be secured and would see the tracks. Browsers can draw 3D, encode video and save files (<a href="How-it-works">how-it-works.html</a>).</td><td>The site is a folder of files. All network access goes from the visitor's browser to open services. No database.</td></tr><tr><td>Open sources without a key</td><td>Project rule (CONTRIBUTING « Conventions »). <code>docs/sources.md</code> logs how each source was checked.</td><td>A new source goes in <code>src/terrain/sources.ts</code>, <code>docs/sources.md</code> and the desktop security policy (<a href="#recipe-source">recipe</a>).</td></tr><tr><td>Two targets from one code base</td><td>Static website and Tauri desktop app share the same <code>dist/</code> (<a href="Architecture-desktop-mobile#desktop-application">docs/architecture/desktop-mobile.md « Desktop application »</a>).</td><td>Files, storage and encoders go through <code>getPlatform()</code>.</td></tr><tr><td>Camera, overlay, film clock, clouds and water are pure functions of progress and film time</td><td>The export renders any frame alone and the film matches the preview (headers of <code>src/flyover/camera.ts</code>, <code>src/overlay/draw.ts</code>, <code>src/film/clock.ts</code>).</td><td>Keep no state between frames in these modules. Add a parameter instead.</td></tr><tr><td>FIT decoded by an in-house reader</td><td>The licence of the Garmin FIT SDK forbids redistribution (README « Licenses »).</td><td><code>src/import/fit.ts</code> reads only the messages a track needs.</td></tr><tr><td>Internationalisation without a library</td><td>Header of <code>src/i18n/index.ts</code>: in-house runtime, no dependency. The reason is not written.</td><td>French defines the shape. A key missing in another language does not compile.</td></tr><tr><td>Tauri 2 for the desktop shell</td><td>Not stated. The code shows a small Rust side (10 commands) locked down by capabilities, on the system web view.</td><td>See <a href="#rust-tauri">part 4</a>.</td></tr><tr><td>Settings validated generically</td><td>Header of <code>src/project/document.ts</code>: a new setting is saved, validated against the type of its default and restored without touching that file.</td><td>Adding a setting is a type, a default and a control (<a href="#recipe-setting">recipe</a>).</td></tr><tr><td>Tailwind 4 and HeroUI 3, wrapped</td><td><code>docs/architecture/interface.md</code> (« Primitives », « Styling »): one shared scale, behaviour and accessibility from React Aria, the project's own tokens.</td><td>Use <code>src/ui/primitives/</code>. Do not import <code>@heroui/react</code> in a screen.</td></tr></tbody></table>

**Where to look**

- [`CHANGELOG.md`](Changelog): the visible changes of every version.
- `ARCHITECTURE.md` and the files of `docs/architecture/`: the design of each part.

**How to modify**

Write the reason of a decision where the decision is made:

1. A local rule: the header comment of the file.
2. A design choice (a library, a data source, a contract): `ARCHITECTURE.md`.
3. A change users see: a line in `CHANGELOG.md`.

<a id="mental-model"></a>
## A mental model for a developer new to the web

This part translates the web vocabulary into classic software terms, then shows each notion in this repository. The analogies are first approximations.

<a id="runtime"></a>
### The browser is the runtime, the web page is the program

A web application is a set of files (JavaScript, CSS, images) that a **browser** downloads and runs. The browser supplies the platform: a UI toolkit (HTML and CSS), 2D and 3D drawing, audio, video encoding, networking, local storage, file saving.

**Analogy** The browser is a virtual machine with a large standard library and a GUI toolkit. The « executable » is a folder of text files. « Installing » is downloading them.

**In this repository.**

- `index.html` is the only page: an empty `<div id="root">` and a script tag for `/src/main.tsx`.
- `src/main.tsx` installs the global services (appearance, language, offline tiles, error toasts, export history and guard, service worker), loads the language, then mounts the React tree.
- The desktop application shows the same page in the web view of the operating system, through [Tauri](#rust-tauri).

<a id="languages"></a>
### HTML, CSS, JavaScript, TypeScript

#### HTML

The tree of elements the browser displays (the DOM). React builds it from code.

**Here** `index.html`, with an inline script that sets the theme before the first paint.

#### CSS

Declarative rules for look and layout, with inheritance and a cascade: later and more specific rules win.

**Here** `src/ui/theme.css` (tokens), `utilities.css`, `primitives/*.css`. See [the UI layer](#ui-layer).

#### JavaScript

The language of the page: dynamically typed, event-driven, `async`/`await` over promises (futures). One main thread handles input, drawing and your code in turns.

**Here** a few `.mjs` tools (`scripts/`, `e2e/`) and `src/platform/serviceWorker.js`. The rest is TypeScript.

#### TypeScript

JavaScript plus static types. The compiler checks them, then erases them: no type exists at run time. The type system is structural: two types are compatible when their shapes match.

**Here** every file of `src/` is `.ts`, or `.tsx` when it contains JSX (the HTML-like notation of React).

The TypeScript settings that shape the code are in `tsconfig.app.json`:

<table class="wide"><thead><tr><th>Setting</th><th>What it means for you</th></tr></thead><tbody><tr><td>strict mode</td><td>Not written in the file: TypeScript enables it by default. An implicit <code>any</code> and an unchecked <code>null</code> are errors.</td></tr><tr><td><code>verbatimModuleSyntax</code></td><td>An import that only brings types is written <code>import type { Track } from '...'</code>.</td></tr><tr><td><code>erasableSyntaxOnly</code></td><td>No <code>enum</code> (use a <code>const</code> array and <code>typeof X[number]</code>, as <code>VIDEO_FPS</code> does). No constructor parameter properties.</td></tr><tr><td><code>noUnusedLocals</code>, <code>noUnusedParameters</code></td><td>An unused variable is an error.</td></tr><tr><td><code>moduleResolution: "bundler"</code>, <code>allowImportingTsExtensions</code></td><td>Imports resolve as the bundler does. <code>'./store'</code> and <code>'./store.ts'</code> both work. The code mostly omits the extension.</td></tr><tr><td><code>noEmit</code></td><td><code>tsc</code> only checks. Vite produces the JavaScript.</td></tr><tr><td><code>tsconfig.node.json</code></td><td>A second project for <code>vite.config.ts</code>, which runs in Node. <code>tsc -b</code> checks both through the references of <code>tsconfig.json</code>.</td></tr></tbody></table>

<a id="npm-vite"></a>
### npm, package.json, Vite: the build chain

#### Node.js and npm

Node runs JavaScript outside a browser. Here it runs the development tools only (build, tests, scripts). npm is the package manager, like Maven or Cargo: `package.json` is the manifest, `package-lock.json` the lock file, `node_modules/` the local install.

**Here** `npm ci` installs exactly the lock file. Use `npm install` only to change a dependency.

#### Vite

Build tool and dev server. In development it serves the source modules one by one and reloads the changed one (hot module replacement). For production it bundles them into a few optimised files, with Rolldown.

**Here** `vite.config.ts`: plugins `react()`, `tailwindcss()` and two local ones (below), `base` from `BASE_PATH`, the `test` block for Vitest.

#### Code splitting and `import()`

A dynamic `import('./X')` loads a module on demand. The bundler emits a separate file (a *chunk*), fetched when the line runs. Like lazy-loading a plugin DLL.

**Here** `React.lazy` for the 3D scene (`src/ui/Stage.tsx`), the export drawer, the offline panel and the atmosphere, `import('mediabunny')` in `export/encoder.ts`, the FIT reader in `import/index.ts`. See [docs/architecture/overview.md « Loading »](Architecture-overview#loading-bundle-splitting).

*package.json: the scripts you will use (excerpt)*

```
"dev": "vite --host 127.0.0.1",
"build": "tsc -b && vite build",
"lint": "oxlint",
"test": "vitest run",
"typecheck": "tsc --noEmit -p tsconfig.app.json",
"e2e": "node e2e/run.mjs",
"e2e:webkit": "node e2e/webkit.mjs",
"tauri:dev": "tauri dev",
"tauri:build": "tauri build",
"notices": "node scripts/third-party-notices.mjs && node scripts/installer-license.mjs"
```

<a id="build-flow"></a>
*The build pipeline. `npm run build` is `tsc -b` then `vite build`; Tauri's `beforeBuildCommand` runs `npm run build` by itself (`src-tauri/tauri.conf.json`). Scroll the diagram sideways to see all of it.*

Two local plugins live in `vite.config.ts`:

- `atmosphereAssets()` copies the sky and cloud textures from `node_modules/@takram/*` into `dist/atmosphere/` and `dist/clouds/`, and serves them in development. Nothing is downloaded from a third party.
- `serviceWorker()` turns `src/platform/serviceWorker.js` into `sw.js`, with the precache list and a build hash filled in ([service worker](#service-worker)).

After a build, `scripts/check-bundle-size.mjs` (CI, `build` job) fails when the first screen exceeds its gzip budget.

<a id="react"></a>
### React: components, props, state, hooks, effects

React builds the interface from **components**: functions that receive inputs (**props**) and return a description of what to show (JSX). You change **state**. React calls the component again, compares the new description with the old one and updates what differs.

**Analogy** An immediate-mode UI with a diff engine: the screen is a pure function of the state.

#### State

Data a component remembers between calls (`useState`), or data shared by many components (a store). Change it by *replacing* values (new object, new array): React and the store detect a change by reference.

#### Hooks

Functions named `use…` that give a component memory and lifecycle: `useState`, `useMemo` (a cached value), `useRef` (a mutable box that triggers no render), `useEffect`. Call them unconditionally at the top of the component. `oxlint` enforces it (`react/rules-of-hooks`).

#### Effects

`useEffect(fn, deps)` runs `fn` after render and again when a dependency changes. Its return value is the cleanup. Like a constructor and destructor tied to inputs. In development `StrictMode` runs it twice to expose leaks.

#### Lazy loading and Suspense

`lazy()` declares a component loaded on first use. `<Suspense fallback=...>` shows a placeholder meanwhile.

**In this repository.** A component trimmed from `src/ui/SettingsPanel.tsx` (`LightSettings`). It reads state with a selector, writes it through an action and renders a labelled slider.

*src/ui/SettingsPanel.tsx (LightSettings, excerpt)*

```
const nightLightEv = useAppStore((s) => s.settings.nightLightEv)
const setSetting = useAppStore((s) => s.setSetting)
...
<SettingRow label={t('light.atmosphere.nightLight')} value={formatEv(nightLightEv)} paths={['nightLightEv']}>
  <RangeField
    label={t('light.atmosphere.nightLight')}
    min={0} max={NIGHT_LIGHT_EV_MAX} step={NIGHT_LIGHT_EV_STEP}
    value={nightLightEv}
    format={formatEv}
    onChange={(ev) => setSetting('nightLightEv', ev)}
  />
</SettingRow>
```

<a id="state"></a>
### State management: one store, selectors, pure modules

The app state lives in a **zustand** store. `create()` returns a hook (`useAppStore`) that holds an object and its actions.

- A component reads with a **selector**: `useAppStore((s) => s.settings.exposureEv)`. It re-renders only when that value changes.
- Code outside React reads with `useAppStore.getState()` and watches with `useAppStore.subscribe(...)`.

**Analogy** One in-memory, observable model with typed commands (actions) and queries (selectors). A selector is like a SQL view: the notification fires only when its result changes.

- **The main store** is `useAppStore` in `src/state/store.ts`: `tracks`, derived `bounds` and `frameOrigin`, `settings` (every project setting, the film included), `playback` (progress, film time, speed), project name, selection.
- **Settings are replaced, not edited.** `setSetting(key, value)` does `set({ settings: { ...get().settings, [key]: value } })`. Undo (`src/project/history.ts`) and the « Modifié » marker (`isProjectDirty` in `src/ui/shell.ts`) rely on that new object.
- **About thirty small stores** hold what is not a project setting: export progress, weather, landmarks, water, offline packs, media table, toasts, preferences, retries. Each is a `create()` in its own module.
- **Pure modules do the computing**: `geo/`, `import/`, `terrain/`, `flyover/`, most of `film/`, `overlay/`, `weather/`, `poster/layout.ts`. They take values and return values. The export reuses them.

<a id="state-flow"></a>
*Unidirectional flow. Components never edit each other; they write to the store and read from it. Everything that is not a user gesture (an import, a fetch result, an undo) also goes through the store. Scroll the diagram sideways to see all of it.*

**The rules.**

- Project data goes in `useAppStore`: it is saved and undone.
- Transient data goes in a small store beside the module that owns it.
- Device preferences (theme, language, layout, interface mode) go in `usePreferences` and `getPlatform().storage`.
- Pure modules take values. Components and hooks read the stores.
- A component selects the smallest value it needs.
- Inside `useFrame`, read with `useAppStore.getState()`, not a hook: a store change then causes no React render.

**Where to look** `src/state/store.ts` (`Settings`, `DEFAULT_SETTINGS`, `AppState`, `resetAppStore`), `src/state/store.test.ts`. List the other stores with `grep -rn "= create<" src`.

**How to modify: a new non-project store**

1. Write `create<State>()(…)` in its module.
2. If it needs start-up wiring, write an `install…` function and call it from `main.tsx`.
3. Reset it in tests: `useX.setState(initial)` in `beforeEach`.
4. If its changes should wake the 3D view, add it to the subscriptions of `renderOnDemand.ts`.

The same parts, in model-view-controller terms:

<a id="mvc"></a>
<table class="wide"><thead><tr><th>Classic role</th><th>Here</th><th>Files</th></tr></thead><tbody><tr><td>Model</td><td>The store and the typed data it holds (<code>Track</code>, <code>Settings</code>, <code>Film</code>), plus the pure modules that compute from them</td><td><code>src/state/store.ts</code>, <code>src/core/types.ts</code>, <code>src/film/model.ts</code>, <code>src/flyover/*</code></td></tr><tr><td>View</td><td>React components for the interface; react-three-fiber components for the 3D scene; the 2D canvas painter for the overlay</td><td><code>src/ui/*.tsx</code>, <code>src/scene/*.tsx</code>, <code>src/overlay/draw.ts</code></td></tr><tr><td>Controller</td><td>Event handlers and action functions that turn a gesture into model changes; the film edits are pure functions (<code>film/timeline.ts</code>) that the component commits as one undo step</td><td><code>src/ui/projectActions.ts</code>, <code>src/ui/importFlow.ts</code>, <code>src/scene/usePacing.ts</code> (<code>editFilm</code>), <code>src/film/timeline.ts</code></td></tr><tr><td>Persistence</td><td>The platform layer (files, key-value storage, caches) and the project document</td><td><code>src/platform/*</code>, <code>src/project/*</code></td></tr></tbody></table>

<a id="three"></a>
### Three.js, react-three-fiber, WebGL, the render loop

#### GPU and WebGL

The GPU draws triangles in parallel. **WebGL** is the browser's API to it (an OpenGL ES profile). You upload geometry and textures, and write *shaders*: small programs run per vertex and per pixel.

#### Three.js

A library that hides most of WebGL behind a *scene graph*: a tree of groups, meshes, lights and a camera. One drawn image is a *frame*.

#### react-three-fiber (R3F)

Lets React components describe the scene tree. `useFrame(cb)` registers a callback run on every frame. Here: three.js 0.187 and fiber 9.

#### The render loop

A game loop: input, update, draw. R3F runs it continuously or *on demand* (`frameloop="demand"`). OpenFlyover draws on demand, to save power when nothing moves.

**In this repository.** The 3D view is `<Canvas>` in `src/scene/FlyoverCanvas.tsx`:

*src/scene/FlyoverCanvas.tsx (excerpt: some layers left out)*

```
<Canvas gl={gl} camera={CAMERA} dpr={[1, pixelRatio]} frameloop="demand" flat shadows="percentage" ...>
  {hasTracks && (
    <TerrainLayer>
      <RenderOnDemand />
      <TrackLines />
      <GlacierLayer />
      <WaterLayer />
      <SnowLayer />
      <ForestLayer />
      <FlyoverRig />
      <CameraRig />
      <Labels />
      <PhotoPins />
      {atmosphere && (<Suspense fallback={null}><AtmosphereLayer /></Suspense>)}
      <ExportController drawOverlay={overlayDrawer.draw} />
    </TerrainLayer>
  )}
</Canvas>
```

- **`TerrainLayer`** creates the terrain engine (`src/terrain/engine.ts`, no React) and shares it with its children through a context (`useTerrainContext`). The children are the layers. The scene mounts once there is a track.
- **On-demand rendering** (`src/scene/renderOnDemand.ts`). Frames are drawn while the film plays, tiles load or the camera fits, and for `WAKE_FRAMES` = 30 frames after a change of the stores the scene reads (`wakeScene()`). The time step is capped at `MAX_FRAME_DELTA_S` = 0.25 s.
- **During an export** the loop is off (`frameloop 'never'`). `ExportController` draws each frame itself.
- **`FlyoverRig`** runs on each frame. It reads progress and film time from the store, computes the view with a pure function (`computeFilmView`, through `filmViewAt` in `scene/filmView.ts`) and places the camera and the marker.
- **Orbiting while paused.** The rig notes that the camera left the film's view (`away` in `scene/handView.ts`). The stage then shows « Revenir à la vue du film ». « Capturer cette image » exports a still with the camera as it is (`startStill`, `poster/export.ts`).
- **Without a GPU** (CI, e2e) Chromium uses a software renderer (SwiftShader): correct but slow. The e2e run uses long timeouts.

<a id="render-pipeline"></a>
*One frame. Top row: shared by the preview and the export. The export adds a frame schedule (`buildFrameSchedule`) and waits until the visible terrain is complete before each render. Scroll the diagram sideways to see all of it.*

<a id="canvas2d"></a>
### Canvas 2D and OffscreenCanvas

A `<canvas>` is a bitmap you draw on with commands (lines, text, images), like a GDI or Cairo surface. An `OffscreenCanvas` is the same without being on screen.

- The film overlay is painted by one function: `drawOverlay(ctx, frame, settings, size, assets, extras)` in `src/overlay/draw.ts`.
- The preview calls it on a transparent canvas over the 3D view (`OverlayCanvas.tsx`), at a pixel ratio of 2 at most.
- The export calls it on an `OffscreenCanvas` for every frame (`composeFrame` in `src/export/capture.ts`).
- The poster works the same way (`src/poster/draw.ts`).
- All sizes derive from the frame size: 1 unit = 1 % of the shorter side.

<a id="workers"></a>
### Web Workers: the tile pool and a timer

A **Web Worker** is a background thread with no access to the page. It talks to the page by messages. The project starts two kinds.

- **Tile workers** (`src/terrain/tileWorker.ts`, `tile.worker.ts`, `tileJob.ts`). A pool of at most four workers (`MAX_WORKERS`) decodes elevation tiles and builds the mesh arrays. `runTileJob` is the same code on the page and in the worker, so the result is identical. Details in [Terrain](#d-terrain).
- **A timer worker** (`createWorkerSleep` in `src/export/capture.ts`). A hidden page gets its timers once a second. The export waits on the timer of a small inline worker instead.

Other heavy work stays on the main thread. The browser decodes images off-thread (`createImageBitmap` in `terrain/fetch.ts`), and the export yields to the event loop once per frame (`yieldToEventLoop` in `export/capture.ts`).

The [service worker](#service-worker) is a different mechanism.

<a id="storage"></a>
### Storage in the browser, and what replaces it on the desktop

<table class="wide"><thead><tr><th>Mechanism</th><th>Analogy</th><th>Used here for</th></tr></thead><tbody><tr><td><code>localStorage</code></td><td>A small synchronous key-value file per application</td><td>Preferences, presets, folds, layout, export history, render queue, caches of weather and landmarks. Always through <code>getPlatform().storage</code> (<code>KeyValueStore</code>), which never throws. Keys start with <code>openflyover.</code> (<code>.preferences.v1</code>, <code>.presets.v1</code>, <code>.shell.v1</code>, <code>.folds.v1</code>, <code>.lanes.v1</code>, <code>.layout.v1</code>, <code>.exportHistory.v1</code>, <code>.weather.v1</code>, <code>.strava.*</code>).</td></tr><tr><td>Cache Storage</td><td>A blob store keyed by URL</td><td>Offline tile packs (<code>openflyover-tiles-v1:&lt;pack&gt;</code>), « Mes projets » (<code>openflyover-projects-v1</code>), the app shell and sky textures (service worker). Needs HTTPS or localhost: the platform reports <code>null</code> otherwise.</td></tr><tr><td>Origin private file system (OPFS)</td><td>A private folder of the site, <code>navigator.storage.getDirectory()</code></td><td>The encoded packets of a resumable export (<code>src/export/resume/storage.ts</code>, directory <code>openflyover-export-resume</code>).</td></tr><tr><td><code>sessionStorage</code></td><td>Memory that dies with the tab</td><td>A flag telling the next start that an export never finished (<code>export/guard.ts</code>).</td></tr><tr><td>IndexedDB</td><td>A transactional object database</td><td><strong>Not used.</strong></td></tr><tr><td>Files</td><td>Open and save dialogs, streaming a large file to disk</td><td>Website: <code>showSaveFilePicker</code> where it exists (Chrome, Edge), else a download. Desktop: the Tauri dialog and fs plugins. Both behind <code>Platform</code>.</td></tr></tbody></table>

On the desktop, `localStorage` still works. Tiles and projects are real files under `<app data>/tiles/` and `<app data>/projects/` (`src/platform/tileCache.ts`, `projectLibrary.ts`).

<a id="service-worker"></a>
### The service worker (website only)

A **service worker** is a script the browser keeps registered for a site. It sits between the page and the network and can answer from a cache, like a local reverse proxy. It makes the site installable and usable offline.

- **Source**: `src/platform/serviceWorker.js`, built into `sw.js` by `vite.config.ts`.
- **What it caches**: the app shell at install, the sky and cloud textures (about 12 MB) on first use.
- **What it leaves alone**: cross-origin requests (tiles, weather). The app has its own tile cache.
- **Share target**: it keeps the files an Android share sends, for the page to read.
- **Registration**: `src/platform/webApp.ts`, in production, on HTTPS, never inside Tauri, once the page has loaded and the browser is idle. It shows « Nouvelle version disponible ».
- **Rule** (file header): it never deletes the caches of the app itself (offline packs, projects).

<a id="webcodecs"></a>
### WebCodecs, mediabunny and the audio pipeline

**WebCodecs** is the browser API to the system's video and audio encoders (`VideoEncoder`). It produces compressed frames, not files. **mediabunny** (npm, MPL-2.0) writes them into an MP4 or WebM container, like the muxer of ffmpeg.

- **Codec choice** (`src/export/encoder.ts`): the first of `CODEC_CANDIDATES` the machine can encode: H.264 in MP4, HEVC in MP4, VP9 in WebM, VP8 in WebM. AV1 (`AV1_CANDIDATE`) is used only when the user picks it.
- **Output**: streamed to disk when the platform allows. mediabunny is loaded lazily.
- **Sound** (`film/audio.ts`): mixed with an `OfflineAudioContext` over the exact film length. The mix is deterministic. Loudness normalisation is optional (`film/loudness.ts`, [export pipeline](#d-export)).
- **Without WebCodecs** (Linux desktop): `export/nativeEncoder.ts` sends raw frames to the system ffmpeg through Rust ([next part](#rust-tauri)).

<a id="ui-layer"></a>
### The UI layer: Tailwind, HeroUI and React Aria

The interface is built from **Tailwind CSS 4** utilities and **HeroUI 3** components. The rules and their reasons are in [docs/architecture/interface.md](Architecture-interface) (« Primitives », « Styling »). This is the working summary.

#### Tailwind utilities

Small single-purpose classes on the element (`flex`, `gap-2`, `text-hint`, `rounded-sm`). A build step generates the CSS of the classes you used. Variants prefix a class with a condition: `hover:`, `touch:`, `phone:`.

#### Tokens and `@theme`

Palette, fonts, radii and shadows are CSS variables declared once in `src/ui/theme.css` (`@theme static { --color-ink: ...; }`). That also creates `bg-ink`, `text-accent`, `font-heading`. The dark theme remaps the *role* variables (`--surface-panel`, `--text-1`) under `:root[data-theme='dark']`.

#### `@utility` classes

A combination used by several components is named once in `src/ui/utilities.css` (`rail-tab`, `panel-head`, `type-label`, `transition-ui`). A string used by one component is a `const` above it (`ROW_LABEL` in `PanelSection.tsx`).

#### HeroUI and React Aria

A component library. Behaviour (keyboard, focus, screen-reader roles, touch) comes from React Aria Components. The look is Tailwind. The project's theme maps HeroUI's variables onto its own tokens.

*src/ui/PanelSection.tsx and src/ui/utilities.css*

```
const ROW_LABEL = 'type-label block min-w-0 flex-1'

@utility type-label {
  @apply text-body font-medium text-text-1;
}
```

**Primitives.**

- Each HeroUI component is wrapped once in `src/ui/primitives/`, with the project's own props: `Button`, `Switch`, `Select`, `Slider`, `Tabs`, `Menu`, `Popover`, `Modal`, `Tip`, `Toast`, `ColorField`, `NumberField`, `TextField` and others.
- They are exported from `primitives/index.ts`. The skin of each is in `primitives/<name>.css`.
- Screens import from `./primitives`, **never from `@heroui/react`**.
- An open menu or popover closes first on Escape: it carries `data-local-escape`, which the shell checks (`handlesOwnEscape`).

**A choice among a few options** is a `RadioGroup`.

- Default look `segmented`: one rounded rail, equal tiles, the chosen one raised.
- An option may carry a small picture above its word (`SegmentedChoice` in `TrackMarkerSection.tsx`).
- More than four options: add the `segmented--grid` class (three tiles a row).
- `look="chips"` and `Chip` are for options that can be ticked together.

**Conventions** (`docs/architecture/interface.md`, « Styling »):

- Class order: position, box, spacing, border and radius, colour, type, state, responsive.
- Style a state through the component's attributes (`data-[selected]:`, `aria-expanded`), not extra classes.
- No colour outside the palette. Contrast of at least 4.5:1.
- Type scale: `text-caption` 11/16, `text-hint` 12/16, `text-body` 14/20, `text-title` 16/24.
- Spacing on a 4 px unit (compact density sets `--spacing: 3.5px`). Control heights 32 and 40 px, 44 on touch.
- Tests select by role, label or `data-testid`, never by a styling class.

**Where to look**

- Build and test configuration: `vite.config.ts`, `tsconfig.app.json`, `tsconfig.node.json`, `.oxlintrc.json`, `package.json`.
- React tree: `src/main.tsx`, `src/App.tsx` and its hooks in `src/ui/` (`useShell`, `useShellShortcuts`, `useStartup`, `useSessionGuards`, `useInspectSelection`, `useFileDrop`), `src/ui/Stage.tsx`.
- Store: `src/state/store.ts` (`Settings`, `DEFAULT_SETTINGS`, `AppState`).
- 3D: `src/scene/FlyoverCanvas.tsx`, `FlyoverRig.tsx`, `renderOnDemand.ts`.
- Styles: `src/ui/theme.css`, `utilities.css`, `appearance.css`, `fonts.css`, `src/ui/primitives/`.

**How to modify**

- **New panel control**: copy the nearest similar row (`SettingRow` and a primitive). [Recipe](#recipe-setting).
- **Colour or spacing**: edit the token, not the component. [Recipe](#recipe-palette).
- **A TypeScript error about an import**: write `import type { X }`.
- **A TypeScript error about `enum`**: use a `const` array.
- **A component re-renders too often**: select a field instead of the whole `settings`, or move the work into `useMemo`.

<a id="rust-tauri"></a>
## The Rust and Tauri part

The desktop application is a thin native shell around the same built site. It lives in `src-tauri/`. It exists for what a web page cannot do well:

- write a very long film straight to disk;
- open a `.opnflvr` project with a double-click;
- encode video on Linux, where the web view has no WebCodecs;
- render a folder of tracks from a terminal;
- read the machine's memory and CPU load.

<a id="tauri-concepts"></a>
### Tauri in plain terms

#### Tauri

A framework that opens a native window holding a **web view** (the system's browser engine: WebView2 on Windows, WebKit on macOS, WebKitGTK on Linux) and loads the site into it. A small Rust program runs beside it. Like Electron, with the system's engine instead of a bundled Chromium and Rust instead of Node.

**Here** Tauri 2 (`src-tauri/Cargo.toml`, `@tauri-apps/cli` and `@tauri-apps/api` in `package.json`).

#### Rust, crate, Cargo

Rust is a compiled language with ownership-based memory safety. No null: `Option<T>`. Errors are values: `Result<T, E>` and the `?` operator. A *crate* is a package. **Cargo** is the build tool and package manager: `Cargo.toml` (manifest), `Cargo.lock` (committed, about 490 crates), `target/` (build output, git-ignored).

#### Tauri command and IPC

A Rust function marked `#[tauri::command]`. The page calls it by name with `invoke('name', args)` and gets a promise. It is an RPC between the web view and the Rust process. Arguments and results are JSON, or raw bytes for a binary body.

**Here** ten commands, listed [below](#rust-commands).

#### Plugins, capabilities, CSP

Plugins add native features (dialogs, files, opening a URL). **Capabilities** are an allow-list: the window may call only the commands and plugin functions granted to it, within file scopes. The **CSP** (content security policy) lists the origins the page may load from or connect to.

**Here** `src-tauri/capabilities/default.json` and the `security.csp` block of `tauri.conf.json`.

<a id="rust-contents"></a>
### What is in `src-tauri/`

<table class="wide"><thead><tr><th>File</th><th>What it does</th></tr></thead><tbody><tr><td><code>Cargo.toml</code></td><td>Crate manifest: name <code>openflyover</code>, <code>rust-version = "1.95"</code>, the library <code>openflyover_lib</code>. Dependencies: <code>tauri</code>, <code>tauri-plugin-dialog</code>, <code>-fs</code>, <code>-oauth</code>, <code>-opener</code>, <code>serde</code>, <code>serde_json</code>, <code>sysinfo</code>. Desktop targets only: <code>tauri-plugin-updater</code> and <code>-process</code>.</td></tr><tr><td><code>src/main.rs</code></td><td>Entry point. Hides the console window on Windows in release, calls <code>openflyover_lib::run()</code>.</td></tr><tr><td><code>src/lib.rs</code></td><td><code>run()</code>: builds the app, registers the plugins and the shared states, runs <code>cli::setup</code> and <code>opened::setup</code>, registers the ten commands in <code>invoke_handler</code>, cancels a running ffmpeg at exit. The updater and process plugins are registered only in a build that merged <code>updater.conf.json</code>.</td></tr><tr><td><code>src/video.rs</code></td><td>The native video encoder. Starts the system <code>ffmpeg</code>, feeds it raw RGBA frames on standard input, writes only the file chosen in the save dialog. Probes for a GPU H.264 encoder (NVENC, then VAAPI), falls back to <code>libx264</code>. Keeps the overlay-only film transparent (WebM/VP9).</td></tr><tr><td><code>src/cli.rs</code></td><td>Command line <code>--rendu</code>, <code>--sortie</code>, <code>--prereglage</code>, <code>--formats</code>. Parses it at start, adds the two folders to the fs scope, hands the request to the page once (<code>cli_render</code>), quits with a code (<code>cli_exit</code>: 0 done, 1 a film failed, 2 bad request).</td></tr><tr><td><code>src/opened.rs</code></td><td>Project and track files given by the system (double-click, « Ouvrir avec », macOS open event). Queues the paths, adds each to the fs scope, gives them to the page (<code>opened_files</code>).</td></tr><tr><td><code>src/system.rs</code></td><td>Memory and CPU load for the status bar (<code>system_stats</code>).</td></tr><tr><td><code>build.rs</code></td><td>Lists the app's commands (<code>COMMANDS</code>). Tauri generates one <code>allow-…</code> permission per command into <code>permissions/autogenerated/*.toml</code> (committed).</td></tr><tr><td><code>tauri.conf.json</code></td><td>Product name, version, identifier. <code>build</code>: <code>beforeDevCommand</code>, <code>devUrl</code> 127.0.0.1:5173, <code>beforeBuildCommand</code>, <code>frontendDist</code><code>../dist</code>. The window: 1440 × 900, minimum 1024 × 700, <code>dragDropEnabled: false</code> (the page receives HTML drops), <code>decorations: false</code> (the top bar of the app replaces the system title bar). The CSP. The bundle: targets, licence, file association for <code>opnflvr</code>, NSIS (<code>installMode: "both"</code>) and WiX in French, macOS disk image, Debian files.</td></tr><tr><td><code>tauri.macos.conf.json</code></td><td>Merged on macOS only. Repeats the main window with <code>titleBarStyle: "Overlay"</code> and <code>hiddenTitle: true</code>: the traffic lights stay, drawn over the top bar.</td></tr><tr><td><code>capabilities/default.json</code></td><td>What the main window may do: dialogs, a list of fs functions, window minimise, maximise and drag, the ten <code>allow-…</code> permissions, oauth, <code>updater:default</code>, <code>process:allow-restart</code>, opening <code>https://*</code> URLs, <code>opener:allow-reveal-item-in-dir</code>, and the fs scope <code>$APPDATA/tiles/**</code> and <code>$APPDATA/projects/**</code>. Its <code>description</code> documents each grant.</td></tr><tr><td><code>updater.conf.json</code></td><td>Merged (<code>--config</code>) only by builds that have the update signing key: <code>createUpdaterArtifacts</code>, the public key, the endpoint (<code>releases/latest/download/latest.json</code>), <code>windows.installMode: "passive"</code>. Without it the app has no updater and the button says so.</td></tr><tr><td><code>installer/</code>, <code>icons/</code>, <code>mime/</code></td><td>Installer images and licence pages (<code>npm run installer-assets</code>, <code>npm run notices</code>), application icons, the shared-mime XML that registers <code>.opnflvr</code> on Linux.</td></tr></tbody></table>

<a id="platform-abstraction"></a>
### How the web code talks to it: the platform layer

The page never tests « am I in Tauri? ». It calls `getPlatform()` (`src/platform/index.ts`), which returns a `Platform` (`src/platform/platform.ts`).

<table class="wide"><thead><tr><th>Member of <code>Platform</code></th><th>Purpose</th></tr></thead><tbody><tr><td>capability flags, <code>storage</code></td><td>What the platform can do. A key-value store that never throws.</td></tr><tr><td><code>openFiles</code>, <code>droppedFiles</code></td><td>Files picked in a dialog or dropped on the window.</td></tr><tr><td><code>saveFile</code>, <code>saveDocument</code></td><td>Save a file. Rewrite a project in place.</td></tr><tr><td><code>createWritableFile</code></td><td>Stream a film to disk.</td></tr><tr><td><code>revealFile</code> (optional)</td><td>Show a file in the system's file manager. Desktop only.</td></tr><tr><td><code>canShareFile</code>, <code>shareFile</code> (optional)</td><td>The share sheet for an exported film, in browsers that share files.</td></tr><tr><td><code>tileCache</code>, <code>projectLibrary</code></td><td>Offline tiles and « Mes projets ». <code>null</code> when the platform has no store for them.</td></tr></tbody></table>

Two implementations exist. `selectPlatform(globalThis)` picks one at start from `isTauriRuntime`:

- `web.ts`: file input, download link, `showSaveFilePicker`, Cache Storage.
- `desktop.ts`: native dialogs and the fs plugin.

<a id="desktop-flow"></a>
*The two targets share everything above the platform layer. Only the right-hand paths exist in the desktop application. Scroll the diagram sideways to see all of it.*

<a id="rust-commands"></a>
### The ten commands, and who calls them

<table class="wide"><thead><tr><th>Command (Rust)</th><th>Called from (TypeScript)</th><th>Purpose</th></tr></thead><tbody><tr><td><code>video_available</code></td><td><code>nativeVideoAvailable</code> in <code>src/export/nativeEncoder.ts</code></td><td>Reports whether <code>ffmpeg</code> is installed and runs.</td></tr><tr><td><code>video_sound</code>, <code>video_open</code>, <code>video_frame</code>, <code>video_finish</code>, <code>video_cancel</code></td><td><code>createNativeVideoEncoder</code> in the same file</td><td>Soundtrack as WAV. Start ffmpeg on the chosen file. One raw RGBA frame per call (header <code>x-video-session</code>). Finish and return the size. Cancel and delete the partial file.</td></tr><tr><td><code>cli_render</code>, <code>cli_exit</code></td><td><code>src/export/cliRender.ts</code></td><td>Fetch the batch request once at start. Quit with a code.</td></tr><tr><td><code>opened_files</code></td><td><code>src/platform/openedFiles.ts</code></td><td>Paths of project files opened by the system.</td></tr><tr><td><code>system_stats</code></td><td><code>src/ui/StatusBar.tsx</code></td><td>Memory and CPU for the performance readout of the status bar.</td></tr></tbody></table>

Plugin calls:

- `plugin:opener|open_url`: `src/platform/externalLinks.ts`.
- `plugin:oauth|…`: `src/platform/oauthRedirect.ts`. The Strava sign-in opens in the system browser and the redirect is caught on 127.0.0.1.
- Dialog and fs functions: `desktop.ts`, `folder.ts`, `tileCache.ts`, `projectLibrary.ts`.

<a id="rust-security"></a>
### Security model

The page may read and write only:

- files picked in a dialog (the dialog plugin adds each path to the fs scope);
- the two command-line folders (added by `cli.rs`);
- project files opened by the system (added by `opened.rs`);
- `$APPDATA/tiles` and `$APPDATA/projects`.

The opener plugin may only open `https` links and show a file in its folder. `video.rs` refuses to write a file outside the scope.

The CSP restricts scripts to `'self'` and lists every tile, weather, Overpass and Strava host. **A new data source must be added to `img-src` or `connect-src` there. Otherwise the desktop app blocks it while the website works.**

<a id="rust-build"></a>
### Building, testing, shipping the desktop app

- **Prerequisites**: Node 24, stable Rust 1.95 or later ([rustup](https://rustup.rs)) and the system libraries listed in [Install the prerequisites](#install).
- **`npm run tauri:dev`**: `beforeDevCommand` starts Vite on a strict port, then the window opens on `http://127.0.0.1:5173`.
- **`npm run tauri:build`**: runs `npm run build`, compiles the crate, makes the installers in `src-tauri/target/release/bundle/`.
- **Rust tests**: `cargo test --locked` in `src-tauri/`. 22 `#[test]` functions (ffmpeg arguments, command-line and opened-file parsing, system stats). They need a `dist/` folder: CI creates a placeholder (`ci.yml`, job `rust`).
- **Installers in CI**: `.github/workflows/desktop.yml`. A manual run gives the installers as artifacts. A tag `v*` creates a draft release, builds on `windows-latest` (`.exe` NSIS and `.msi`), `macos-latest` (universal `.dmg`) and `ubuntu-22.04` (`.deb` and AppImage), then publishes the release when all three succeeded.
- **Signing** is optional and driven by repository secrets ([docs/installers.md](Installers)).
- **Updates**: the step « Updater key (optional) » merges `updater.conf.json` when the secret `TAURI_SIGNING_PRIVATE_KEY` exists. The release then carries the `.sig` files and `latest.json` that the update button reads. The release must be published, not a draft ([set-up](Installers#automatic-updates-maintainer-setup)).
- **Version numbers to keep equal**: see [the release procedure](#release).
- **Icons**: `npm run icons` renders them from `src-tauri/icons/source/` (`icon.svg`, `icon-maskable.svg`). Do not use `npx tauri icon` alone. Keep only the files listed in `tauri.conf.json` ([docs/deploying.md](Deploying)).

**What has been run**

[docs/deploying.md](Deploying) says the desktop app has been run on Windows. CI builds the macOS and Linux installers, but the documents report no run on real machines. Treat macOS and Linux behaviour as unverified when you debug.

**Where to look**

- Rust: `src-tauri/src/lib.rs` first (the list of commands), then the file of the command.
- Permissions and policy: `src-tauri/capabilities/default.json`, `src-tauri/tauri.conf.json`, `src-tauri/build.rs`.
- TypeScript side: `src/platform/`, `src/export/nativeEncoder.ts`, `src/export/cliRender.ts`.
- Design: [docs/architecture/desktop-mobile.md « Desktop application »](Architecture-desktop-mobile#desktop-application), [« Video export without WebCodecs (Linux) »](Architecture-desktop-mobile#video-export-without-webcodecs-linux).

**How to modify**

**Add a Rust command.**

1. Write `#[tauri::command] pub fn my_command(...)` in a module of `src-tauri/src/`.
2. Add it to `tauri::generate_handler![...]` in `lib.rs`.
3. Add its name (snake case) to `COMMANDS` in `build.rs`.
4. Build. Commit the new `permissions/autogenerated/my_command.toml`.
5. Add `"allow-my-command"` (dashes) to `capabilities/default.json`.
6. Call it with `invoke('my_command', args)` from a module that reaches Tauri through `import('@tauri-apps/api/core')`, as `nativeEncoder.ts` does. Make `invoke` injectable so a unit test can fake it.
7. Add a Rust `#[test]` for any parsing or argument logic.

**Allow a new host.**

1. Add it to the `csp` in `tauri.conf.json`: `img-src` for tiles, `connect-src` for fetches.
2. If a tile host sends no CORS header, add it to `TILE_PROXIES` in `vite.config.ts` (development only).

**Allow a new folder.**

1. Prefer a dialog: it grants its own scope.
2. Otherwise extend `fs:scope` in `capabilities/default.json` and say why in its description.

**Verify**: `cargo test --locked` in `src-tauri/`, then `npm run tauri:dev` and use the feature in the real window. The e2e suite does not start Tauri.

<a id="repo-tour"></a>
## Repository tour

Read in this order: the tree, the module map, the import table, the data flow.

<a id="tree"></a>
### The tree, annotated

*Every top-level directory and every `src/` module. Generated or ignored directories: `node_modules/`, `dist/`, `coverage/`, `src-tauri/target/` (see `.gitignore`). Scroll the diagram sideways to see all of it.*

<a id="module-map"></a>
### The module map

The folders of `src/` fall into layers ([docs/architecture/overview.md « Development rules »](Architecture-overview#development-rules)).

- **Rule kept today**: no file of `geo/`, `import/` or `terrain/` imports React or react-three-fiber.
- **Convention, not a guarantee**: dependencies point downward. The table below shows upward imports (`state/` imports default values from `scene/`, `film/` imports the editing hooks of `scene/`).
- When you add an import, prefer the downward direction.

<a id="module-svg"></a>
*Layers as intended. Heavier outline: the heart of the rendering (`flyover/` and `film/` compute what the scene and the export draw). Scroll the diagram sideways to see all of it.*

<a id="module-table"></a>
### Who imports whom (computed from the code)

Computed from the `import` statements of the non-test files of `src/` on 2026-12-18. A folder is listed under « Imported by » when one of its files imports a file of the row's folder. Recompute it after a large refactor.

<table class="wide nowrap"><thead><tr><th>Folder</th><th>Role</th><th>Imported by (folders)</th><th>Imports (folders)</th></tr></thead><tbody><tr><td><code>src/core/</code></td><td>shared contracts (<code>types.ts</code>), small helpers, device budget</td><td><code>export</code><code>film</code><code>flyover</code><code>geo</code><code>import</code><code>offline</code><code>osm</code><code>overlay</code><code>plan</code><code>platform</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>strava</code><code>terrain</code><code>ui</code><code>weather</code></td><td><code>i18n</code></td></tr><tr><td><code>src/export/</code></td><td>video, still image, batch and command-line rendering, export store and history, resumable export</td><td><code>film</code><code>overlay</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>ui</code></td><td><code>core</code><code>film</code><code>flyover</code><code>geo</code><code>i18n</code><code>import</code><code>offline</code><code>osm</code><code>overlay</code><code>platform</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>terrain</code><code>ui</code><code>weather</code></td></tr><tr><td><code>src/film/</code></td><td>the edited film: model, clock, timeline edits, automatic film, media, music</td><td><code>export</code><code>flyover</code><code>overlay</code><code>project</code><code>scene</code><code>state</code><code>ui</code></td><td><code>core</code><code>export</code><code>flyover</code><code>i18n</code><code>import</code><code>osm</code><code>overlay</code><code>project</code><code>scene</code><code>state</code><code>weather</code></td></tr><tr><td><code>src/flyover/</code></td><td>path, camera, pacing, sun, climbs, ghost race, stages</td><td><code>export</code><code>film</code><code>import</code><code>offline</code><code>osm</code><code>overlay</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>terrain</code><code>ui</code><code>weather</code></td><td><code>core</code><code>film</code><code>geo</code><code>i18n</code><code>import</code><code>osm</code><code>scene</code></td></tr><tr><td><code>src/geo/</code></td><td>WGS84 and local-frame maths, Web Mercator tiles, geoid</td><td><code>export</code><code>flyover</code><code>import</code><code>offline</code><code>plan</code><code>poster</code><code>scene</code><code>state</code><code>terrain</code><code>ui</code><code>weather</code></td><td><code>core</code></td></tr><tr><td><code>src/i18n/</code></td><td>messages in five languages, <code>t()</code>, number and date formats</td><td><code>core</code><code>export</code><code>film</code><code>flyover</code><code>import</code><code>offline</code><code>osm</code><code>overlay</code><code>plan</code><code>platform</code><code>poster</code><code>project</code><code>scene</code><code>strava</code><code>terrain</code><code>ui</code><code>weather</code></td><td>none</td></tr><tr><td><code>src/import/</code></td><td>track readers (GPX, FIT, IGC, KML), statistics, chaining, track tools</td><td><code>export</code><code>film</code><code>flyover</code><code>osm</code><code>overlay</code><code>plan</code><code>poster</code><code>project</code><code>scene</code><code>strava</code><code>terrain</code><code>ui</code></td><td><code>core</code><code>flyover</code><code>geo</code><code>i18n</code><code>osm</code><code>ui</code></td></tr><tr><td><code>src/offline/</code></td><td>offline tile packs (plan, policy, download, registry)</td><td><code>export</code><code>ui</code></td><td><code>core</code><code>flyover</code><code>geo</code><code>i18n</code><code>platform</code><code>terrain</code></td></tr><tr><td><code>src/osm/</code></td><td>OpenStreetMap landmarks, water, forests, glaciers and region through Overpass</td><td><code>export</code><code>film</code><code>flyover</code><code>import</code><code>overlay</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>ui</code></td><td><code>core</code><code>flyover</code><code>i18n</code><code>import</code><code>platform</code><code>scene</code><code>ui</code></td></tr><tr><td><code>src/overlay/</code></td><td>the 2D overlay drawn over the film (<code>drawOverlay</code>)</td><td><code>export</code><code>film</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>terrain</code><code>ui</code></td><td><code>core</code><code>export</code><code>film</code><code>flyover</code><code>i18n</code><code>import</code><code>osm</code><code>project</code><code>scene</code><code>state</code><code>terrain</code><code>ui</code><code>weather</code></td></tr><tr><td><code>src/plan/</code></td><td>estimated times of a planned outing</td><td><code>ui</code></td><td><code>core</code><code>geo</code><code>i18n</code><code>import</code></td></tr><tr><td><code>src/platform/</code></td><td>website or desktop behind one interface, service worker, storage</td><td><code>export</code><code>offline</code><code>osm</code><code>poster</code><code>project</code><code>state</code><code>strava</code><code>ui</code><code>weather</code></td><td><code>core</code><code>i18n</code><code>ui</code></td></tr><tr><td><code>src/poster/</code></td><td>printable poster layout and drawing</td><td><code>export</code><code>project</code><code>state</code><code>ui</code></td><td><code>core</code><code>export</code><code>flyover</code><code>geo</code><code>i18n</code><code>import</code><code>osm</code><code>overlay</code><code>platform</code><code>scene</code><code>state</code><code>terrain</code><code>ui</code><code>weather</code></td></tr><tr><td><code>src/project/</code></td><td>project document, file format, undo history, presets</td><td><code>export</code><code>film</code><code>overlay</code><code>scene</code><code>ui</code></td><td><code>core</code><code>export</code><code>film</code><code>flyover</code><code>i18n</code><code>import</code><code>osm</code><code>overlay</code><code>platform</code><code>poster</code><code>scene</code><code>state</code><code>terrain</code><code>weather</code></td></tr><tr><td><code>src/scene/</code></td><td>the 3D view: react-three-fiber components and their pure helpers</td><td><code>export</code><code>film</code><code>flyover</code><code>osm</code><code>overlay</code><code>poster</code><code>project</code><code>state</code><code>ui</code></td><td><code>core</code><code>export</code><code>film</code><code>flyover</code><code>geo</code><code>i18n</code><code>import</code><code>osm</code><code>overlay</code><code>project</code><code>state</code><code>terrain</code><code>ui</code><code>weather</code></td></tr><tr><td><code>src/state/</code></td><td>the main zustand store (<code>useAppStore</code>), retries of failed fetches</td><td><code>export</code><code>film</code><code>overlay</code><code>poster</code><code>project</code><code>scene</code><code>terrain</code><code>ui</code></td><td><code>core</code><code>export</code><code>film</code><code>flyover</code><code>geo</code><code>osm</code><code>overlay</code><code>platform</code><code>poster</code><code>scene</code><code>terrain</code><code>weather</code></td></tr><tr><td><code>src/strava/</code></td><td>Strava import through the user's own application</td><td><code>ui</code></td><td><code>core</code><code>i18n</code><code>import</code><code>platform</code></td></tr><tr><td><code>src/terrain/</code></td><td>tile sources, downloads, heights, imagery, meshes, level of detail, tile workers</td><td><code>export</code><code>offline</code><code>overlay</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>ui</code></td><td><code>core</code><code>flyover</code><code>geo</code><code>i18n</code><code>import</code><code>overlay</code><code>state</code></td></tr><tr><td><code>src/ui/</code></td><td>the interface: shell, panels, timeline, primitives, CSS</td><td><code>export</code><code>import</code><code>osm</code><code>overlay</code><code>platform</code><code>poster</code><code>scene</code></td><td><code>core</code><code>export</code><code>film</code><code>flyover</code><code>geo</code><code>i18n</code><code>import</code><code>offline</code><code>osm</code><code>overlay</code><code>plan</code><code>platform</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>strava</code><code>terrain</code><code>weather</code></td></tr><tr><td><code>src/weather/</code></td><td>Open-Meteo weather and its effect on the scene</td><td><code>export</code><code>film</code><code>overlay</code><code>poster</code><code>project</code><code>scene</code><code>state</code><code>ui</code></td><td><code>core</code><code>flyover</code><code>geo</code><code>i18n</code><code>platform</code></td></tr></tbody></table>

<a id="module-files"></a>
### Key files of each module

<table class="wide"><thead><tr><th>Folder</th><th>Read first</th><th>Then</th></tr></thead><tbody><tr><td><code>core/</code></td><td><code>types.ts</code>: the shared contracts. Do not change the shape of an exported interface without updating every consumer and ARCHITECTURE.md (its header says so).</td><td><code>math.ts</code> (<code>clamp</code>, binary searches), <code>errors.ts</code> (<code>errorMessage</code>), <code>guards.ts</code>, <code>deviceBudget.ts</code> (phone vs computer limits)</td></tr><tr><td><code>geo/</code></td><td><code>ellipsoid.ts</code> (<code>lonLatToEcef</code>, <code>createLocalFrame</code>), <code>mercator.ts</code> (tile maths), <code>lonLat.ts</code> (<code>haversineM</code>, <code>centroid</code>: no three.js, so the first screen stays light)</td><td><code>geoid.ts</code> and the generated <code>egm96Grid.ts</code> (<code>scripts/gen-geoid.mjs</code>)</td></tr><tr><td><code>import/</code></td><td><code>index.ts</code> (<code>importFile</code>, <code>importText</code>)</td><td><code>gpx.ts</code> (<code>parseGpx</code>, on <code>DOMParser</code>), <code>fit.ts</code> (<code>parseFit</code>, in-house decoder), <code>stats.ts</code> (<code>computeStats</code>, <code>buildTrack</code>, <code>densify</code>), <code>chain.ts</code> (<code>chainTracks</code>), <code>igc.ts</code>, <code>kml.ts</code>, <code>kmz.ts</code>, <code>records.ts</code>, <code>tools/</code></td></tr><tr><td><code>terrain/</code></td><td><code>sources.ts</code> (catalogue of tile sources, the single source of truth)</td><td><code>fetch.ts</code> (priority queue, cache), <code>dem.ts</code>, <code>heightField.ts</code>, <code>imagery.ts</code>, <code>mesh.ts</code>, <code>quadtree.ts</code> (level of detail), <code>engine.ts</code> (the whole engine), <code>tileWorker.ts</code> and <code>tileJob.ts</code> (tile workers), <code>elevation.ts</code> (elevation for tracks without)</td></tr><tr><td><code>flyover/</code></td><td><code>path.ts</code> (<code>buildTrackPath</code>, <code>samplePath</code>), <code>camera.ts</code> (<code>computeCameraView</code>), <code>filmCamera.ts</code> (<code>computeFilmView</code>)</td><td><code>pacing.ts</code>, <code>smooth.ts</code>, <code>timeSmoothing.ts</code>, <code>sun.ts</code>, <code>nights.ts</code>, <code>climbs.ts</code>, <code>trackColor.ts</code>, <code>race.ts</code>, <code>sequence.ts</code>, <code>follow.ts</code>, <code>cameraSettings.ts</code>, <code>cameraKeys.ts</code>, <code>filmAudit.ts</code> (camera audit: <a href="#debug">Debugging</a>)</td></tr><tr><td><code>film/</code></td><td><code>model.ts</code> (<code>Film</code>, <code>DEFAULT_FILM</code>), <code>clock.ts</code> (<code>buildFilmClock</code>, <code>filmClockFor</code>)</td><td><code>autoFilm.ts</code> (automatic film), <code>assemble.ts</code> (automatic stops), <code>timeline.ts</code> (pure edits), <code>paramKeys.ts</code>, <code>markerKeys.ts</code>, <code>junctions.ts</code>, <code>cards.ts</code>, <code>pois.ts</code>, <code>reorder.ts</code>, <code>media.ts</code>, <code>video.ts</code>, <code>audio.ts</code>, <code>beats.ts</code>, <code>exif.ts</code>, <code>days.ts</code> (the days of a multi-day track and their cards), <code>workArea.ts</code> (in and out points), <code>loudness.ts</code> (loudness measure and peak limiter)</td></tr><tr><td><code>scene/</code></td><td><code>FlyoverCanvas.tsx</code>, <code>TerrainLayer.tsx</code>, <code>FlyoverRig.tsx</code>, <code>renderOnDemand.ts</code></td><td><code>CameraRig.tsx</code>, <code>TrackLines.tsx</code>, <code>TrackPicker.tsx</code>, <code>Labels.tsx</code>, <code>AtmosphereLayer.tsx</code>, <code>CloudsLayer.tsx</code>, <code>CloudSeaSurface.tsx</code>, <code>WaterLayer.tsx</code>, <code>ForestLayer.tsx</code>, <code>RegionHighlight.tsx</code>, <code>SnowLayer.tsx</code>, <code>GradingComposer.tsx</code>, <code>usePacing.ts</code> (hooks that feed the film clock from the stores); pure helpers beside them (<code>grading.ts</code>, <code>lens.ts</code>, <code>markerSettings.ts</code>, <code>exposure.ts</code>…)</td></tr><tr><td><code>overlay/</code></td><td><code>draw.ts</code> (<code>drawOverlay</code>), <code>settings.ts</code></td><td><code>data.ts</code>, <code>themes.ts</code>, <code>structures.ts</code>, <code>assets.ts</code>, <code>exportOverlay.ts</code>, <code>OverlayCanvas.tsx</code></td></tr><tr><td><code>export/</code></td><td><code>ExportController.tsx</code> (<code>runExport</code>), <code>schedule.ts</code>, <code>capture.ts</code>, <code>encoder.ts</code>, <code>store.ts</code></td><td><code>nativeEncoder.ts</code>, <code>batch.ts</code>, <code>trackFilms.ts</code>, <code>queue.ts</code>, <code>cliRender.ts</code>, <code>qualityTier.ts</code>, <code>history.ts</code>, <code>historyStore.ts</code>, <code>diagnostic.ts</code>, <code>guard.ts</code>, <code>gpuTimer.ts</code>, <code>handover.ts</code> (how a composed frame reaches the encoder, measured on the first frames), <code>sequenceEncoder.ts</code> (PNG image sequence), <code>resume/</code> (resumable export)</td></tr><tr><td><code>poster/</code></td><td><code>settings.ts</code>, <code>layout.ts</code>, <code>draw.ts</code></td><td><code>content.ts</code>, <code>view.ts</code>, <code>export.ts</code>, <code>PosterPanel.tsx</code></td></tr><tr><td><code>project/</code></td><td><code>document.ts</code> (<code>serializeProject</code>, <code>parseProject</code>, <code>SETTING_CHECKS</code>, <code>MIGRATIONS</code>)</td><td><code>file.ts</code> (<code>.opnflvr</code> container), <code>apply.ts</code>, <code>history.ts</code> (undo), <code>presets.ts</code></td></tr><tr><td><code>platform/</code></td><td><code>platform.ts</code> (the <code>Platform</code> contract), <code>index.ts</code> (<code>getPlatform</code>)</td><td><code>web.ts</code>, <code>desktop.ts</code>, <code>folder.ts</code>, <code>tileCache.ts</code>, <code>projectLibrary.ts</code>, <code>openedFiles.ts</code>, <code>oauthRedirect.ts</code>, <code>externalLinks.ts</code>, <code>updater.ts</code> (update check, desktop only), <code>webApp.ts</code>, <code>serviceWorker.js</code></td></tr><tr><td><code>offline/</code></td><td><code>plan.ts</code> (which tiles), <code>policy.ts</code> (what each source allows)</td><td><code>download.ts</code>, <code>packs.ts</code>, <code>store.ts</code></td></tr><tr><td><code>weather/</code></td><td><code>openMeteo.ts</code> (requests, cache), <code>series.ts</code> (data model)</td><td><code>sceneWeather.ts</code>, <code>sceneClouds.ts</code>, <code>snowLine.ts</code> (the snow line), <code>store.ts</code></td></tr><tr><td><code>osm/</code></td><td><code>overpass.ts</code> (queries), <code>landmarks.ts</code> (filtering, priorities)</td><td><code>water.ts</code>, <code>forest.ts</code>, <code>region.ts</code>, <code>store.ts</code></td></tr><tr><td><code>plan/</code>, <code>strava/</code></td><td><code>plan/timing.ts</code>; <code>strava/api.ts</code></td><td><code>strava/track.ts</code></td></tr><tr><td><code>state/</code></td><td><code>store.ts</code></td><td><code>retry.ts</code> (new tries of failed fetches)</td></tr><tr><td><code>i18n/</code></td><td><code>index.ts</code> (<code>t</code>, <code>useT</code>), <code>languages.ts</code>, <code>messages.ts</code></td><td><code>format.ts</code> (numbers, dates), <code>rich.tsx</code>, <code>&lt;language&gt;/&lt;domain&gt;.ts</code> (<code>fr</code>, <code>en</code>, <code>es</code>, <code>it</code>, <code>de</code>)</td></tr><tr><td><code>ui/</code></td><td><code>shell.ts</code> (pure shell logic), <code>TopBar.tsx</code>, <code>AppMenu.tsx</code> (the OpenFlyover menu of the logo), <code>Stage.tsx</code>, <code>PanelSection.tsx</code> (<code>PanelSection</code>, <code>SettingRow</code>, <code>RangeField</code>)</td><td>one <code>*Panel.tsx</code> per rail tab, <code>MyFilmPanel.tsx</code> and <code>PlaybackBar.tsx</code> (express path), <code>uiMode.ts</code>, <code>Timeline.tsx</code> and <code>src/ui/timeline/</code>, <code>FilmInspector.tsx</code>, <code>ErrorBoundary.tsx</code>, <code>errorToasts.ts</code>, <code>searchSections.ts</code>, <code>ExportPanel.tsx</code>, <code>projectActions.ts</code>, <code>importFlow.ts</code>, <code>preferences.ts</code>, <code>appearance.ts</code>, <code>shortcuts.ts</code>, <code>toast.ts</code>, <code>icons.tsx</code>, <code>Flag.tsx</code> and <code>LanguageMenu.tsx</code>, <code>whatsNew.ts</code> and <code>WhatsNewDialog.tsx</code>, <code>UpdatesSection.tsx</code>, <code>LandmarkMap.tsx</code>, <code>KeyControls.tsx</code>, <code>primitives/</code>, the CSS files</td></tr></tbody></table>

- Each file starts with a header comment: what it is, its rules, where the design is described. Read it first.
- Tests sit beside the code: `camera.ts` is tested by `camera.test.ts`.
- Fixtures are in `__fixtures__/` folders.

<a id="contracts"></a>
### The shared contracts: `src/core/types.ts`

One file of about 380 lines holds the vocabulary every module shares. Read it once in full.

<table class="wide"><thead><tr><th>Group</th><th>Types</th></tr></thead><tbody><tr><td>Geography</td><td><code>LonLat</code>, <code>LonLatBounds</code> (west, south, east, north), <code>LocalFrame</code> (origin, ECEF matrices, <code>toLocal</code>, <code>toLonLat</code>)</td></tr><tr><td>Tracks</td><td><code>TrackPoint</code> (lon, lat, optional <code>ele</code>, <code>time</code>, <code>hr</code>, <code>cad</code>, <code>power</code>, <code>temp</code>), <code>TrackSegment</code>, <code>TrackStats</code>, <code>Track</code> (id, name, source <code>'gpx' | 'fit' | 'strava'</code>, segments, stats, bounds, colour, waypoints, flags for estimated times and elevation), <code>Waypoint</code></td></tr><tr><td>Tile sources</td><td><code>TileKey</code> (z, x, y), <code>TileSourceBase</code> (URL template, zoom range, tile size, attribution, coverage), <code>TerrainSource</code>, <code>ImagerySource</code>, <code>DemEncoding</code></td></tr><tr><td>Terrain</td><td><code>HeightGrid</code>, <code>TerrainEngineOptions</code>, <code>TerrainEngine</code> (<code>group</code>, <code>update</code>, <code>sampleHeight</code>, <code>setOptions</code>, <code>onChange</code>, <code>stats</code>, <code>prefetch</code>, <code>setExporting</code>…), <code>TerrainStats</code>, <code>TileFetcher</code>, <code>BuildTileGeometryOptions</code>, <code>LoadImageryTexture</code></td></tr></tbody></table>

<a id="coordinates"></a>
### Coordinate systems and units

The project fixes its coordinate systems once (`src/core/types.ts` header, [docs/architecture/overview.md « Coordinate conventions »](Architecture-overview#coordinate-conventions-see-srccoretypests)).

<a id="coord-svg"></a>
*From a recorded position to a pixel. `createLocalFrame(lon, lat)` (`geo/ellipsoid.ts`) builds the frame; `computeFrameOrigin` (`state/store.ts`) picks its origin once, when the first track is added. Scroll the diagram sideways to see all of it.*

<table class="wide"><thead><tr><th>Quantity</th><th>Unit and convention</th><th>Where</th></tr></thead><tbody><tr><td>Longitude, latitude</td><td>WGS84 decimal degrees</td><td><code>LonLat</code>, <code>TrackPoint</code></td></tr><tr><td>Height</td><td>metres above mean sea level (as in GPX / FIT and elevation tiles); the scene is placed as if they were ellipsoid heights, so the scene sits N (the geoid undulation, <code>geo/geoid.ts</code>) too low, which only matters for the atmosphere and clouds (<code>mslLocalToEcef</code>)</td><td><code>TrackPoint.ele</code>, terrain</td></tr><tr><td>Time of a point</td><td>milliseconds since 1970 (<code>TrackPoint.time</code>)</td><td><code>import/</code>, <code>flyover/path.ts</code></td></tr><tr><td>Distance</td><td>metres, cumulative along the path</td><td><code>flyover/path.ts</code></td></tr><tr><td>Progress</td><td>0 to 1, the fraction of ground distance along the track: where the marker is</td><td><code>playback.progress</code></td></tr><tr><td>Film time</td><td>seconds at speed ×1 from the very first frame (opening included): when in the film</td><td><code>playback.timeS</code>, <code>film/clock.ts</code></td></tr><tr><td>Scene axes</td><td>+X east, +Y up, +Z south, metres, origin at the local frame</td><td>everything in three.js space</td></tr><tr><td>Tile key</td><td><code>{ z, x, y }</code>, Google/XYZ scheme, <code>y = 0</code> at the north</td><td><code>TileKey</code>, <code>geo/mercator.ts</code></td></tr><tr><td>Overlay size</td><td>1 u = 1 % of the shorter side of the frame; safe margin 5 % of each side</td><td><code>overlay/draw.ts</code></td></tr></tbody></table>

<a id="data-flow"></a>
### The data flow, from a GPX file to an exported film

<a id="flow-svg"></a>
*Solid arrows: the main path (the export loop re-renders the same scene frame by frame). Dashed: data fetched in the background (tiles, weather, landmarks) and the project file that stores and restores the store. Scroll the diagram sideways to see all of it.*

1. **Open a file.** « Ouvrir », a drop on the window, « Essayer avec l'exemple » or a Strava activity. `openFiles` (`src/ui/projectActions.ts`) splits projects from tracks (`routeOpenedFiles`). `importTrackFiles` then `runImport` build one job per file. With tracks already in the project, `OpenChoiceDialog` asks: add, new project or cancel.
2. **Parse.** `importFile` (`src/import/index.ts`) refuses a file over `MAX_TRACK_FILE_BYTES` (64 MB), then picks the parser of the extension (GPX, FIT, IGC, KML, KMZ). `buildTrack` (`import/stats.ts`) computes the statistics. `assignColors` gives each track a colour. One failing file never stops the others (`runImportJobs`).
3. **Complete and store.** `importFiles` (`src/ui/importFlow.ts`) fills missing elevations from the terrain (`completeImportedElevations`) and calls `useAppStore.addTracks`. That recomputes `bounds`, fixes `frameOrigin` once (`computeFrameOrigin`) and bumps `fitRequest`. For the first track, it also picks the aerial photos of the track's country (`defaultImageryFor`) unless the user chose a source.
4. **Make the film of the first track.** After the first import into an empty project, `runImport` applies the « Standard » gabarit (`applyAutoFilm(FIRST_AUTO_FILM)`) with the marker of the activity read from the file, then starts playback ([automatic film](#d-film)).
5. **Build the scene.** `FlyoverCanvas` mounts `TerrainLayer`, which creates the terrain engine for the local frame. `CameraRig` fits the camera on `fitRequest`. Each frame, the engine selects tiles by screen-space error, fetches them and builds meshes ([terrain](#d-terrain)).
6. **Compute the film.** `useFilmClock()` (`src/scene/usePacing.ts`) turns the track, the film, the flight duration, the pacing and the landmarks into a `FilmClock` (`filmClockFor` in `src/film/clock.ts`): a pure mapping from film time to phase (opening, flight, stop, closing) and progress.
7. **Play.** `FlyoverRig` advances `playback` (`setProgress(progress, timeS)`), calls `filmViewAt` and places the camera and the marker. `OverlayCanvas` redraws the overlay.
8. **Fetch side data.** The panels call `syncWeather` (`weather/store.ts`) and `syncLandmarks` (`osm/store.ts`) from effects. Small stores publish the results to the sky, clouds, labels and overlay. The side panels stay mounted for that reason. A failed fetch is tried again ([failed fetches](#d-data)).
9. **Export.** `ExportPanel` calls `useExportStore.getState().start(request)`. `ExportController`, mounted in the canvas, runs `runExport` ([export pipeline](#d-export)).
10. **Save.** `serializeProject`, then `encodeProjectFile` (gzip with a signature), then `getPlatform().saveDocument`.

**Where to look**

- Reading order of the code: `src/core/types.ts`, `src/state/store.ts`, `src/film/model.ts`, `clock.ts`, `src/flyover/filmCamera.ts`, `src/scene/FlyoverCanvas.tsx`, `src/export/ExportController.tsx`, `capture.ts`.
- [docs/architecture/overview.md « Modules »](Architecture-overview#modules): the exports of every file.

**How to modify**

**Find the owner of a behaviour.**

1. Search the French label in `src/i18n/fr/` to get its key.
2. Search the key in `src/ui/` to get the component.
3. Follow the store field the component reads.

**Add computing code.**

1. Put it in the lowest folder that fits, with no React and no store import.
2. Put a test beside it.
3. Read the stores only from components and hooks.

**A new top-level folder in `src/`** is rarely right. Use the module that owns the concept. If you add one, update `docs/architecture/overview.md` « Modules ».

<a id="domains"></a>
## Core domains, one by one

Each domain has the same shape: what it does, the idea to keep in mind, the code, the tests, the usual changes. The full design is in `ARCHITECTURE.md`.

<a id="d-import"></a>
### Import and geography

**What.** Turns a GPX, FIT, IGC or KML file, a Strava activity or a planned route into a `Track`. Converts between geographic, Earth-centred, local and tile coordinates.

**Key idea.** A track is plain data, built once. The path, the camera, the overlay and the weather derive from it and cache per track object.

- **Entry** (`import/index.ts`): `importFile` picks the parser from the extension (`supportedExtension`: gpx, fit, igc, kml, kmz). A file over `MAX_TRACK_FILE_BYTES` (64 MB) is refused unread, with a message.
- **GPX** (`import/gpx.ts`, `parseGpx`): the browser's `DOMParser`, matching on `localName` so any extension vocabulary works. A time without a zone is read as UTC.
- **FIT** (`import/fit.ts`, `parseFit`): an in-house binary decoder. Reads record, hr, session, sport and activity messages. Loaded when the first `.fit` arrives.
- **IGC, KML, KMZ**: `import/igc.ts`, `kml.ts`, `kmz.ts`.
- **Statistics** (`import/stats.ts`): distance, bounds, duration. Ascent and descent come from smoothed elevations with a hysteresis threshold, so GPS jitter does not count as climbing.
- **Missing elevation** (`terrain/elevation.ts`): heights are read from the terrain tiles, at import for usual outings, otherwise with « Calculer l'altitude ». `Track.elevationEstimated` records it.
- **Corrected figures** (« Corriger les chiffres », `Track.statsOverride`): figures typed by hand for the cards (`prepareOverlayTrack`) and the poster (`correctedStats`). `Track.stats` stays what the points say.
- **Records** (`import/records.ts`, `detectRecords`): steepest climb, fastest kilometre and others, found in the track itself. They become landmarks ([below](#d-data)).
- **Planned outing** (`plan/timing.ts`): a route without times gets estimated ones from a date, a start time, an activity and a pace.
- **Strava** (`strava/`): the user brings their own Strava application. The client id and secret stay in the platform storage and go only to strava.com. Each request is given up after 30 s (`STRAVA_REQUEST_TIMEOUT_MS`).
- **Chaining** (`import/chain.ts`): several tracks merged into one route. Items placed on the old tracks are not moved.
- **Geo** (`geo/`): `createLocalFrame`, `lonLatToEcef`, tile maths (`tilesForBounds`, `tileBounds`, `parentOf`, `childrenOf`), geoid undulation (`geoidUndulation`). `egm96Grid.ts` is generated by `scripts/gen-geoid.mjs`: edit the script.

**Track tools** (« Outils de la trace », `import/tools/`).

- Seven pure functions on the segments of a track: `trim`, `cutSection`, `removeSpikes`, `removePauses`, `simplify`, `reverse`, `shiftTime`. `trackToGpx` exports.
- Each returns the *same array* when it has nothing to do. The dialog reads that as « nothing to change ».
- `withSegments` (`common.ts`) builds the new `Track`: stats and bounds recomputed, invalidated corrected figures cleared.
- `distanceMap` and `film/remap.ts` (`remapFilm`) move what the film anchors in metres.
- Screen: `ui/TrackTools.tsx` (a window with a before and after preview, `TrackPreview.tsx`, one panel per tool over a shared `ToolFrame`).
- `ui/applyTrackTool.ts` applies the result through `replaceTracks`, with an « Annuler » message.

**Where to look**

- Code: `src/import/`, `src/geo/`, `src/ui/importFlow.ts`, `src/ui/projectActions.ts`.
- Tests: `src/import/*.test.ts` (fixtures in `src/import/__fixtures__/`), `src/geo/*.test.ts`.
- Design: [Modules](Architecture-overview#modules), [Track chaining](Architecture-track#track-chaining), [Strava import](Architecture-data#strava-import).

**How to modify: read a new file type**

1. Write `parseX(...): Track[]` that ends with `buildTrack`.
2. Add its extension to `SupportedExtension`, `supportedExtension` and the `switch` of `importFile` (`import/index.ts`).
3. Add it to the dialog filters in `ui/projectActions.ts` (`chooseTracksToImport`, `chooseFilesToOpen`).
4. Add a fixture and tests.
5. If it is a new origin, add the value to `Track['source']` in `core/types.ts`.

**How to modify: add a track tool**

1. Write a pure function in `src/import/tools/<tool>.ts`, from `Segments` and options to `Segments`. Return the input array when nothing changes. Never return fewer than two points.
2. Test it in `tools.test.ts` on synthetic tracks: empty, one point, no time, several segments.
3. In `ui/TrackTools.tsx`: add its id to `TOOLS`, its name and hint to `TOOL_NAMES` and `TOOL_HINTS`, a panel that renders `ToolFrame`, and an entry in `DIALOGS`. A tool that needs times goes in `NEEDS_TIMES`.
4. Add the keys `track.tools.<tool>.*` to the five `i18n/*/track.ts`.
5. If the tool removes or turns stretches, give `applyTrackTool` the `anchors` (`removed` point ranges, or `reversed`).
6. Add its entry to `INVALIDATED` (`common.ts`) for the corrected figures it makes wrong.

<a id="d-terrain"></a>
### Terrain and imagery: fetch, cache, level of detail

**What.** Builds the 3D ground from open tiles. Elevation tiles become a height grid, aerial photos a texture. A quadtree decides which tiles to show at which detail.

**Key idea.** A tile splits into its four children only when its triangles would look bigger than about 3 pixels (`errorTargetPx`). The parent stays until the children are ready, so the ground never flashes empty.

#### Sources (`terrain/sources.ts`)

- The single source of truth. `buildTileUrl(source, key)` builds URLs, `sourceCovers` tests coverage. Each value was checked by hand: the log is `docs/sources.md`.
- `TERRAIN_SOURCES`: `mapterhorn` (default), `aws-terrarium`.
- `IMAGERY_SOURCES`: `ign-ortho`, `swisstopo`, `eox-s2cloudless`, `arcgis-world-imagery`, the national photos (`pnoa-es`, `cuzk-ortofoto`, `pdok-luchtfoto`, `lu-ortho`, `nrw-dop`, `bayern-dop`, `basemap-at`, `gsi-photo`, `usgs-imagery`) and the maps (`ign-plan`, `swisstopo-carte`, `opentopomap`).
- **Default**: `DEFAULT_SETTINGS.imagerySourceId` is `ign-ortho`. For the first track, `addTracks` picks the photos of its country (`defaultImageryFor`, outlines in `geo/countryOutlines.ts`), else Esri World Imagery. A source the user picked is kept.
- **Removed ids** map to a replacement in `REMOVED_IMAGERY_SOURCES` (`project/document.ts`).
- **« Date des photos »** (`terrain/imageryDates.ts`, setting `imageryDate`): an IGN year of flight, or a release of Esri's Wayback archive. `datedImagerySource` gives the engine a source with its own id and the latest photos as `fallback`. The export preload and the offline plan use the same dated source.

#### Fetch (`terrain/fetch.ts`, `createTileFetcher`)

- `fetch()` then `createImageBitmap()`, behind a priority queue per server.
- 12 requests at once by default, or the `maxRequests` of the source when lower (`maxRequestsFor`).
- Requests in flight are de-duplicated. Bitmaps go in an LRU cache sized by `deviceBudget()`.
- A transient error (network, 5xx, 429, 400) is retried after 250 ms, 1 s and 4 s.
- Time limits: 8 s for the server's answer (`TILE_ANSWER_TIMEOUT_MS`), 30 s for the whole request (`TILE_REQUEST_TIMEOUT_MS`). A request over a limit is retried like a network error.
- Offline packs are read before the network (`setStoredTileReader`).

#### Heights and mesh

- **Heights** (`dem.ts`): Terrarium encoding `h = R*256 + G + B/256 − 32768`. A pixel with alpha 0 or the all-zero sentinel is « no data ».
- `heightField.ts` answers `sampleHeight(lon, lat)` from the deepest loaded tile. The engine's own `sampleHeight` reads the tile actually drawn: the track draping and the camera use that one.
- **Mesh** (`mesh.ts`): 64 segments per tile edge (65 × 65 vertices) in the local frame, plus *skirts* (lowered edges) that hide cracks between detail levels.

#### Tile workers (`tileWorker.ts`, `tile.worker.ts`, `tileJob.ts`)

- Decoding a tile and building its mesh arrays takes a few milliseconds, tens with the sea cleaning. A pool of at most four Web Workers does both.
- `runTileJob` is the same function on the page and in the worker: same heights, same mesh.
- The page keeps the height grid and builds the Three.js geometry from the arrays.
- **Fallback**: where workers are unavailable, `buildTileOffThread` answers « not done » and the engine builds the tile itself.
- **Watchdog**: a worker silent for 30 s (`WORKER_ANSWER_TIMEOUT_MS`) is replaced. Its tiles go back to the page.
- **First-tile check**: the first tile of a session is built by both and compared. If they differ, the workers are dropped for the session.
- For the export, a tile counts as ready only when its answer has been attached.

#### Imagery (`imagery.ts`)

- For a terrain tile at zoom z, the imagery sub-tiles at z + `imageryZoomOffset` are drawn into one canvas texture.
- The finer levels apply only to tiles at the deepest zoom of the relief (`imageryOffsetOf` in `engine.ts`).
- The canvas is released once the GPU has it, and redrawn after a WebGL context loss.
- **IGN at sea**: the fine photos (z13 and finer) stop a few kilometres offshore, white beyond. A partly white tile is cut (`cutWhite`) over the first coarser tile without white. The sea of a fine tile is drawn from its z12 ancestor, and the photo fades within about 600 m of the shore (`withoutSea`, `landField`).
- **« Couleurs de l’imagerie »** (`imageryGradingShader.ts`, setting `imageryGrading`): a patch of the tile material with six sliders (brightness, contrast, saturation, temperature, tint, « Verdure »), for every imagery source. `greenerColour` is the formula of « Verdure » in TypeScript, tested. `TerrainLayer` sets the uniforms per frame. With all six at 0 the image is untouched. A new IGN project starts on `IGN_IMAGERY_GRADING`, the look of the former « Couleurs vives ».

#### Engine

- `quadtree.ts` decides what to draw and load. `engine.ts` owns loading, unloading, retries and the Three.js group.
- Dependencies are injected (`EngineDeps`): tests run without network or GPU.
- In an export, `setExporting(true)` makes the engine retry failed tiles and report `pendingVisibleTiles`, so the export waits for a complete image. The look-ahead (`prefetch`) has its own share of the loads.
- **Phones**: `core/deviceBudget.ts` lowers caches, texture size and pixel ratio on touch devices. The level of detail holds a tile cap there (`lodFactor`).

#### Globe (`scene/GlobeSurface.tsx`)

- A region view framed from 500 km or farther draws a sphere under the flat terrain, with EOX's 2016 mosaic (z3, or z4 near the track on a computer).
- Its own shader (`globeMaterial`). A copy drawn over the terrain fades in from 1,500 to 3,000 km.
- From high up, the screen-space effects fade: aerial perspective (`aerialStrengthAt`), clouds, their shadows and the weather haze (`cloudFadeAt`).
- EOX is credited when the film uses the globe.

**Where to look**

- Code: `src/terrain/`, `src/scene/TerrainLayer.tsx`, `terrainContext.ts`, `terrainLayerSetup.ts`, `src/core/deviceBudget.ts`, `vite.config.ts` (`TILE_PROXIES`).
- Tests: `src/terrain/*.test.ts` (engine with fake downloads), `src/scene/TerrainLayer.test.tsx`.
- Design: [Terrain engine](Architecture-terrain#terrain-engine--design), [Device budget](Architecture-desktop-mobile#device-budget-srccoredevicebudgetts).

**How to modify**

- **A new tile source**: [recipe](#recipe-source).
- **A different level-of-detail trade-off**:

  1. Change `errorTargetPx` in the engine options, or `EngineTuning` in `engine.ts`.
  2. Measure again on a phone. The phone tile cap is tuned: a cap too high gives white or flipping tiles.

<a id="d-flyover"></a>
### Flyover camera and pacing

**What.** Decides where the camera is and where it looks, at every instant.

**Key idea.** The view is a *pure function* of progress, film time, camera settings and a terrain height sampler. `computeCameraView` keeps no memory between frames. The export computes any frame alone and the preview matches it.

#### Path (`flyover/path.ts`)

- A track flattened into a polyline indexed by cumulative distance. `samplePath(path, distanceM)` maps progress to a position at constant ground speed.
- `trackPathOf` caches per track. `smooth.ts` averages GPS jitter (`smoothedTrackPath`). The marker, the camera and the drawn line use the same smoothed positions.

#### Camera (`camera.ts`, `cameraSettings.ts`)

- **Six styles** (`CAMERA_STYLES`): chase, sway, orbit, top, cinematic, free. Free follows only the keyframes (`freeView` in `filmCamera.ts`).
- **« Hauteur » stops** (`CAMERA_HEIGHTS`): distance and tilt together. `cameraHeightStop` finds the stop a camera is at, or the nearest.
- **Presets** (`CAMERA_PRESETS`): kept as data for the gabarits of the automatic film and for the camera tests. The panel does not show them.
- **Ground**: the camera and its aim stand on the ground smoothed over 4 s of film (`GROUND_SMOOTHING_S`). A dome over the terrain keeps the camera above the ground (`terrainDomeY`, `MIN_TERRAIN_CLEARANCE_M`).
- **Line of sight**: the film raises the camera only where the marker would stay hidden 1.5 s or more (`sightNeedY`, `SIGHT_HOLD_S` in `filmCamera.ts`).
- **Time-based motions** (orbit, cinematic swing) follow the film time, so they keep moving while the progress is held. `timeSmoothing.ts` smooths in film time.
- **Self-correction**, with no setting: heading averaged over at least a second, more smoothing where the marker runs fast, ground clearance kept between keyframes. See « The camera corrects itself » in `docs/architecture/flyover-camera.md`.

#### Film camera (`filmCamera.ts`, `computeFilmView`)

- Wraps the flight camera with the opening and closing shots (`SHOT_STYLES`: aucune, descente, saut, situation, balayage), the camera of a stop (orbit, wide, fixed), camera keys and the region view.
- **Lift** (`shotLift`, `liftedBlend`): over steep relief, the extra height a shot needs is read at 40 fixed points and spread over the neighbours. A ridge becomes a gentle hump. It is a function of the shot only.
- With several tracks, `follow.ts` says what the camera follows.

#### Audit (`filmAudit.ts`)

- `replayFilm`, `auditPoses`, `auditFilmCamera` replay a film at 30 frames a second and list the problems with their time.
- **Jolt**: a sudden change of speed above `AUDIT_JOLT_LIMIT` = 0.025 (a calm flight stays under 0.006).
- **Whip**: the view turns faster than `AUDIT_WHIP_LIMIT` = 280 degrees a second (a calm flight stays under 90).
- Also: a camera too close to the ground, a marker out of the frame.
- It runs from a test, not from the interface ([Debugging](#debug)). A bug found on a real project becomes a case of its test.

#### Pacing (`pacing.ts`)

- Only the mapping from film time to progress changes (raised-cosine transitions, stops, speed portions). Progress stays the fraction of distance.
- `flightPacing(...)` returns `totalTime`, `progressAtTime`, `timeAtProgress`.
- The default flight lasts 60 s, adjustable from 15 to 600 s in 1 s steps. Only `flyoverDurationS` is stored.
- `flightSpeed.ts` converts that duration to the marker's average speed (km/h, and « × l'allure réelle » against the *moving* time, `movingTimeS`) and back. « Régler par » in `ui/FlightDurationField.tsx` sets either.
- With « Garder la durée du survol », stops and speed portions are taken inside the duration. Nights and holds between stages are always added (`flightExtras`).

#### Sun, climbs, colours, several tracks

- `sun.ts`: the sun date under the marker. The sun of the opening and closing shots: « Accéléré » is a time lapse of `shotSunHoursOf(shot)` hours (4 by default, 1 to 12 through `FilmShot.sunHours`), added by `shotSunDate`.
- `climbs.ts`: detected climbs, categories 4 to HC.
- `trackColor.ts`: colour by speed, slope, elevation, heart rate, with viridis and magma scales.
- `nights.ts`: on a multi-day track, each night spent resting is a pause of the film clock, with a dusk, a night and a dawn. « Pause à chaque nuit » keeps or drops the pause of each night.
- `film/days.ts`: the days of such a track and their figures. « Vue haute pendant la nuit » is `dayViewAt` in `filmCamera.ts`.
- `sequence.ts` (« À la suite »: stages flown one after the other), `bilan.ts` (« Bilan »: a year of outings), `race.ts` (« En parallèle »: ghost race and leaderboard).

**Where to look**

- Code: `src/flyover/`, `src/scene/FlyoverRig.tsx` (applies the view), `src/scene/filmView.ts`.
- Tests: `src/flyover/*.test.ts`, with continuity checks (`__fixtures__/smoothness.ts`) and `filmAudit.test.ts`.
- Design: [Flyover](Architecture-flyover-camera#flyover).

**How to modify**

**New camera style.**

1. Add it to `CAMERA_STYLES` and `CAMERA_STYLE_LABELS` in `cameraSettings.ts`.
2. Add the key `camera.style.<id>` to the `camera.ts` of each language.
3. Handle it where `camera.ts` switches on the style. Make it a function of film time only.
4. Add it to the continuity test.

**New « Hauteur » stop.** One entry in `CAMERA_HEIGHTS` (keep them ordered by height), plus its `camera.height.<id>` and `camera.heightHint.<id>` messages.

**New preset.** One entry in `CAMERA_PRESETS`, plus its `camera.preset.<id>` messages.

Never store anything between frames.

<a id="d-film"></a>
### The film and the timeline

**What.** The edited film: what is added on top of the flight along the first track.

**Key idea.** `settings.film` is plain data. One pure mapping, the *film clock*, says what the film shows at a film time. The timeline only turns gestures into pure edits.

#### Model and clock

- **Model** (`film/model.ts`): `Film` holds `opening` and `closing` shots, `stops`, `speeds`, `cameraKeys`, `paramKeys`, `markerKeys`, `texts`, `media`, `audio`, `pois`, `nights`, `dayCards`, junctions and stage durations. Ids are stable (`stop-3`, `text-1`). `DEFAULT_FILM`, `isValidFilm` and `withFilmDefaults` make it saveable.
- **Clock** (`film/clock.ts`): the opening shot, the flight with pacing, speed portions and stops, the closing shot. `clock.stateAt(timeS)` returns a `FilmState`: `phase`, `progress`, `flightTimeS`, the current stop. Preview and export both use it.
- **Nights**: on a multi-day track, each night is a pause of the clock (dusk, night and dawn last the seconds of `film.nights`). Deleting its block adds its date to `film.nights.skipped`. `clock.days` lists the days with the time of their card.
- **Automatic stops** (`film/assemble.ts`): « Arrêts automatiques » is off by default (`DEFAULT_FILM.autoStops` is `false`). When on, stops are generated at highlights (passes, summits, records, and with `autoStopsPlaces` a few villages, huts, lakes). The first edit of a stop writes the generated ones out (`materializeStops`).

#### Automatic film and the express path

- **Gabarits** (`film/autoFilm.ts`): three templates, ids `reel`, `resume`, `souvenir`, shown as « Court 30 s », « Standard 1 min » and « Long 1 min 30 ».
- A gabarit is one row of `AUTO_FILM_TEMPLATES`: total length, opening and closing lengths, export format (`PLATFORM_PRESETS`), camera preset, overlay style, counters, figures of the closing card, day or stage cards.
- `autoFilmSettings(settings, id, { days, stages })` is pure: settings in, settings out.
- `applyAutoFilm(id)` (`ui/autoFilm.ts`) applies it in one undo step (`applySettings` inside `getSettingsHistory().transaction`), calls `followFlightTiming`, and shows a message with « Annuler ».
- **Never touched**: the texts the user typed, the stops, the places the user gave the cards. There is no music.
- **At first import**: `runImport` (`ui/projectActions.ts`) applies `FIRST_AUTO_FILM` (« Standard ») to the first track of an empty project, sets the marker from the activity, and starts playback. Opening a project or adding a track changes no setting.
- **In the editor**: « Film automatique » is the first section of the « Survol » tab (`AutoFilmSection`, `ui/AutoFilmDialog.tsx`). Each gabarit is a radio card. Its facts come from `autoFilmFacts(tpl)`, so the card states only what the row does.
- **Express path « Mon film »** (mode « Débutant »): `ui/MyFilmPanel.tsx` is the only film tab. It sets the length (a gabarit), the format (16:9 or 9:16), the style and the activity. `ui/PlaybackBar.tsx` replaces the timeline. « Personnaliser » switches to « Confirmé ». It sets settings the editor has: none is its own.
- **Modes** (`ui/uiMode.ts`, `Preferences.uiMode`): « Débutant », « Confirmé », « Expert ». A mode only hides. A first launch asks which one (`ui/ModeChoice.tsx`).

#### Edits and the timeline

- **Pure edits** (`film/timeline.ts`): time and pixel scale, snapping, add, remove, drag, attach a text to a stop.
- **Commit**: the component calls `editFilm(edit, { stops, step })` (`scene/usePacing.ts`). It materialises stops, lets attached items follow moved stops and speed sections (`followStops`, `routeTime`), and commits one undo step.
- **Several blocks**: Ctrl + click picks several texts, photos, videos or music clips. One drag moves them all (`dragBlocks`). Ctrl+C and Ctrl+V use the app's own clipboard (`copyBlocks`, `pasteBlocks`, `ui/blockClipboard.ts`).
- **Ripple**: Shift+Delete, or Shift while dragging an end, shifts the later blocks of the lane (`rippleRemove`, `rippleDrag`). Stops, speed sections and keys are not copied or rippled: they sit at a place of the route, in metres.
- **Work area** (`film/workArea.ts`: `markIn`, `markOut`, `loopTime`): I and O set an in and an out point, Shift+X clears them. The preview loops inside. It is not saved, not an undo step, and the export renders the whole film.
- **Lanes** (`ui/laneState.ts`): a row can be folded and locked. Both are kept on the device (`openflyover.lanes.v1`), not in the project.
- **Zoom**: Z zooms to the selected block, else the work area, else the whole film (`zoomToSpan`).
- **Filmstrip** (`ui/Filmstrip.tsx`): small frames along a wide video block, read once per clip with mediabunny, never saved.
- **Keyboard**: the list of the help dialog is `SHORTCUTS` in `ui/shortcuts.ts`. The keys that act on the film are handled by `src/ui/SeekShortcuts.tsx`; those of the shell (Escape, search, save, export) by `src/ui/useShellShortcuts.ts`.
- The timeline screen is `src/ui/Timeline.tsx` and the folder `src/ui/timeline/` (gestures, zoom, lanes, bar, menus).

#### Cards

- **Opening title and closing card** (`film/cards.ts`): blocks of the « Textes » lane. Their data stays in the overlay settings (`overlay.title`, `overlay.end`).
- Dragging the block or an edge writes `title.window` or `end.window` (`CardWindow`: start and end in film seconds). Delete switches the card off and keeps its settings.
- The inspector is shared (`ui/FilmInspector.tsx`): the card block and the shot block open the same panel.
- What a card shows besides its title is `CardExtras` (`overlay/settings.ts`): `figures`, `line`, `image`, `showProfile`, `showMinimap`, all optional. `titleWidget` and `endWidget` draw them (`draw.ts`).

#### Photos on the terrain

The pictures and clips of the timeline stand on the relief as pins, and the flight camera turns towards them. Setting: `settings.labels.photoPins`, checkbox in `ui/LabelSettings.tsx`.

- **Where** (`film/photoPins.ts`, pure): `photoPins(media, path, clock, table)` gives one `PhotoPin` per medium. The pin stands at the track point nearest to the EXIF position (within `PIN_MAX_OFF_M` and `PIN_MAX_FROM_MARKER_M`), else under the marker at the medium's start.
- **Aim** (`flyover/pinAim.ts`): `pinAimWeight` rises over `PIN_APPROACH_S` before the photo, holds while it is on screen, falls over `PIN_RELEASE_S`. Pins share at most `PIN_AIM_SHARE` of the way.
- **Camera**: `computeFilmView` takes `options.pins` and turns the aim with `aimTowardsPins`. The camera does not move. It stays a pure function of film time. `filmViewAt` (`scene/filmView.ts`) is the only place that reads the store.
- **Drawing** (`scene/PhotoPins.tsx`): three sprites per pin, sized as a share of the frame height (`PIN_REFERENCE_HEIGHT_PX`), so the preview and every export resolution show the same pin.
- **Decluttering** (`scene/pinLayout.ts`, `layoutPins`, pure): pins stack up to `MAX_PIN_LEVELS` and keep clear of the 3D labels (`scene/labelRects.ts`).
- **Limits**: a video gets only the pin of its start. No pin on the poster.
- **Old projects**: a project saved without the setting opens with it off (`upgradeLabelSettings`).
- **Tests**: `film/photoPins.test.ts`, `flyover/pinAim.test.ts`, `scene/pinLayout.test.ts`, `scene/labelModel.test.ts`.
- **By eye**: `node e2e/photo-pins-shots.mjs <folder>` loads the sample headless, adds three photos and saves PNG frames of the stage.

#### Keys, media, music

- **Keys** pin values along the track: camera keys (`flyover/cameraKeys.ts`), parameter keys (`film/paramKeys.ts`) and marker keys (`film/markerKeys.ts`).
- `FILM_PARAMS` lists the keyable settings: speed, exposure, sun hour, saturation, contrast, warmth, vignette, vibrance, tint, shadows, highlights, 3D-label opacity, share of the weather.
- The ◀ ◇ ▶ controls (`ui/KeyControls.tsx`) add or remove the key under the playhead (`toggleParamKeyHere`, `toggleMarkerKeyHere`, `toggleKeyframe`).
- Once a setting has keys, its slider edits the key at the playhead (`useKeyedValue` in `scene/usePacing.ts`). Orbiting on a camera key writes the pose into it (`scene/FlyoverRig.tsx`).
- **Media table** (`film/media.ts`): maps an id to a downscaled picture or to the original clip or sound bytes. Settings and undo hold only ids. The project stays one file.
- **Music** (`film/audio.ts`, `beats.ts`): volume envelopes (fades, ducking) shared by preview and export, beat detection for snapping.

**Where to look**

- Code: `src/film/`, `src/ui/Timeline.tsx` and `src/ui/timeline/`, `src/ui/FilmInspector.tsx`, `src/ui/MyFilmPanel.tsx`, `src/scene/usePacing.ts`.
- Tests: `src/film/*.test.ts`, `src/ui/Timeline.test.tsx`, `MyFilmPanel.test.tsx`, `autoFilm.test.ts`, e2e scenarios « timeline » and « image-cle ».
- Design: [Film and timeline](Architecture-film#film-and-timeline), [The film at import](Architecture-film#the-film-at-import), « Automatic film ».

**How to modify: a new kind of block**

1. Add its type and defaults to `film/model.ts`, and to `isValidFilm` and `withFilmDefaults`.
2. Add its pure add, move and remove functions to `film/timeline.ts`, with tests.
3. If it changes time, make `buildFilmClock` aware of it.
4. Draw it as a lane in the timeline (`src/ui/`) and edit it in `ui/FilmInspector.tsx`.
5. Add the messages in every language.
6. Make the overlay or the scene read it from the clock state, never from wall time.

The film is part of `Settings`: saving and undo need no extra code.

**How to modify: tune or add a gabarit**

1. Edit its row in `AUTO_FILM_TEMPLATES` and the test `film/autoFilm.test.ts`.
2. Look at the film: `node e2e/gabarit-shots.mjs <folder> reel,resume,souvenir` applies each gabarit to the sample headless and saves PNG frames spread over the film.
3. Check on them: title and closing card readable for three seconds, over snow and over forest. At most four figures on a card. A smooth camera on the vertical format.
4. To add one: add its id to `AUTO_FILM_IDS`, its row to `AUTO_FILM_TEMPLATES`, `AUTO_FILM_LABELS` and `ACCENTS` (the compiler flags a missing one), and the key `film.auto.<id>.name` in the five languages.

<a id="d-overlay"></a>
### Overlay and widgets

**What.** Everything drawn over the 3D image: opening and closing cards, counters, elevation profile, mini-map, weather, logos, free text, leaderboard, timeline texts and photos, credits.

**Key idea.** These are not page elements. One synchronous function, `drawOverlay`, paints a 2D canvas for the preview and for the export.

- **Settings** (`overlay/settings.ts`): `OverlaySettings` holds `enabled`, `style`, `title`, `end`, `counters`, `profile`, `logos` (one to four), `text`, `weather`, `minimap`, `leaderboard`, `credits`, optional `overrides` and `labelColors`. With `DEFAULT_OVERLAY`, `isValidOverlay`, `withOverlayDefaults`.
- **Placement**: a widget has an anchor on a 3 × 3 grid (`OVERLAY_ANCHORS`), a size and optionally a free position (`free`), stored as a share of the safe area. It keeps its place in every format.
- **Styles** (`themes.ts`, `structures.ts`): seven styles (`OVERLAY_STYLES`). Cinéma, Journal de bord and Tableau sportif have a structure of their own. A style's layout is applied when it is chosen (`withStyleLayout`).
- **Data** (`data.ts`): `prepareOverlayTrack` does the per-track work once. `overlayFrameAt(data, progress)` is a cheap pure function.
- **Day cards** are not texts: `dayCardAt` reads the film time and the figures of each day at every frame, and `dayWidget` (`draw.ts`) draws them.
- **Card windows**: the opening title and the closing card fade inside their window (`titleCardOpacityOf`, `endCardOpacityOf`).
- **Drawing** (`draw.ts`): everything derives from the frame size (1 u = 1 % of the shorter side). Fonts and logos are loaded beforehand (`assets.ts`), because drawing is synchronous.
- **Layout per format**: `layoutWidgets` stacks the widgets. `fitWidgets` (pure) then keeps every box inside the safe area and off the others, and scales a box down when there is no room.

  - In 9:16 and 4:5 it also keeps clear of the platform interface (`phoneInterfaceFor`).
  - The pass runs once per frame size and settings.
  - Timeline texts, photos and the track legend are not part of it.
- **Not in the film**: HTML over the 3D view, such as the « Zones de sécurité » guides. To appear in the film, an element must be a widget drawn here.
- **Export bridge** (`exportOverlay.ts`): `createOverlayDrawer`, with media frames decoded before each frame is composed.

**Where to look**

- Code: `src/overlay/`, `src/ui/OverlayPanel.tsx`, `src/film/cards.ts`.
- Tests: `src/overlay/*.test.ts`, `src/ui/OverlayPanel.test.tsx`.
- Design: [Film overlay](Architecture-film#film-overlay).

**How to modify** [Recipe: add a film widget](#recipe-widget).

<a id="d-data"></a>
### Weather and OpenStreetMap data

**What.** Open data fetched from the user's browser: weather from Open-Meteo, landmarks, water, forests, glaciers and regions from OpenStreetMap through Overpass.

**Key idea.** Each result is a pure function of (data, instant, place, setting) once fetched. The export renders the same weather for the same frame.

#### Weather (`weather/`)

- `openMeteo.ts`: a few places sampled along the track, the hourly values of its days in one request to the archive (past outing) or the forecast (up to `FORECAST_DAYS` = 16 days ahead).
- Cache per place and UTC day: archive days in memory and storage, forecast for 3 hours.
- A request is given up after 30 s (`WEATHER_REQUEST_TIMEOUT_MS`).
- An HTTP 429 becomes a message that names the quota used up (`tooManyMessage`). The stages of « À la suite » are fetched one at a time (`syncStageWeather`).
- `series.ts`: the data model, with interpolation in time and place.
- `sceneWeather.ts`: scene parameters (dimmed sun, haze, veiled sky, exposure). `sceneClouds.ts`: cloud layers, read at up to 12 places along the track. Cloud shadows: setting `cloudShadows`, `scene/cloudShaders.ts`.
- `store.ts`: holds the result. `syncWeather` is idempotent, so effects may call it freely.

#### Snow (« Neige »)

- Snow depth, snowfall and temperature come with the weather request.
- `weather/snowLine.ts` (pure): no snow on the ground and none falling means no snow. Otherwise the snow line is the altitude where the mean temperature reaches 0 °C (6.5 °C per 1,000 m). With 2 cm or more on the ground, the line cannot be above the station. The constants are at the top of the file.
- `terrain/snowShader.ts`: a patch of each tile's material turns the ground white above the line. The look is tuned in the `fragmentSnow` string.
- `scene/SnowLayer.tsx` hands the line to the shader on every frame. It depends only on the film progress.
- Setting `settings.snow` (`meteo`, `manuelle`, `aucune`), panel `SnowControl` in `ui/SettingsPanel.tsx`.
- Tests: `weather/snowLine.test.ts`, `terrain/snowShader.test.ts` (the patch still fits three's shader).

#### Landmarks (`osm/`)

- `overpass.ts`: one bounded query per track (a bounding box, not `around:`), one request at a time, the next endpoint when one fails (the one that works is remembered), form-encoded POST, cached for 30 days (`CACHE_TTL_MS`).
- `landmarks.ts`: distance to the track is computed locally. Changing the kinds or the distance sends no request.
- Each landmark is « Auto », « Toujours » or « Jamais » (`landmarkMode`, `withMode`). The density caps the Auto ones.
- `ui/LandmarkMap.tsx`: the window with the map and the profile to pick them.
- **Records** (`import/records.ts`) feed `recordLandmarks` (`osm/landmarks.ts`). They are landmarks of kind `'record'`: same modes, 3D label, candidate stops (`stopCandidates` in `film/assemble.ts`).
- `osm/region.ts`: the administrative region highlighted by the « situation » shot.

#### Water, glaciers, forests

- **Water** (`osm/water.ts`, `scene/WaterLayer.tsx`): the switch « Reflets sur les lacs et rivières » (`settings.water`). Two cached Overpass requests per track: `waterQuery` (lakes and river areas as polygons) and `waterLinesQuery` (rivers, canals and streams mapped as lines).
- A line becomes a ribbon (`scene/riverStrip.ts`), laid on the relief every 10 m (`STRIP_STEP_M`). Its width is the `width` tag, else `LINE_WIDTH_M` (river 12 m, canal 8 m, stream 2.5 m).
- **The sea is not drawn**: the photos show it. `osm/coast.ts` holds the sea code (`seaPolygons`, `SEA_LIFT_M`), which receives no coastline today.
- **Glaciers** follow « Neige » (drawn unless it is « Aucune »). `osm/glacier.ts` asks for the `natural=glacier` polygons within 5 km and keeps the large ones. `scene/glacierMesh.ts` builds the mesh, `GlacierLayer.tsx` places it, `glacierMaterial.ts` sets the look (`fragmentGlacier`).
- **Forests** (setting « Forêts »): `osm/forest.ts` fetches the polygons. `scene/forestPoints.ts` places one tree per grid cell with a hash, so the trees never move between runs. It works by 1.5 km chunks and stops at `maxTrees` (`core/deviceBudget.ts`). `scene/treeGeometry.ts` holds two shapes. `scene/ForestLayer.tsx` draws the chunks within 6 km of the camera.

#### Failed fetches

- `FetchChips` (`src/ui/StatusBar.tsx`) shows the layers still loading and the failed ones: weather, landmarks, region, water, forest, glacier.
- While a layer is failed and none is loading, it counts a new try after a growing wait: 10, 30, 60 then 300 s (`retryDelayMs` in `src/state/retry.ts`), and at once when the network comes back. Not while a film renders.
- The loaders ask again when `useRetryStore`'s `tries` changes (`scene/useTrackResults.ts`, `GlacierLayer.tsx`).

**Privacy and terms.** Services receive the tile area, a few points rounded to 1 km for the weather, and the box around the track for landmarks. Open-Meteo is for non-commercial use. Esri tiles follow Esri's terms (`README.md` « Data sources »).

**Where to look**

- Code: `src/weather/`, `src/osm/`, `src/state/retry.ts`, `src/ui/WeatherPanel.tsx`, `LandmarkPanel.tsx`, `src/scene/Labels.tsx`, `WaterLayer.tsx`, `ForestLayer.tsx`, `CloudsLayer.tsx`.
- Tests: `src/weather/*.test.ts`, `src/osm/*.test.ts` (network mocked).
- Design: [Historical weather](Architecture-data#historical-weather), [OpenStreetMap landmarks](Architecture-data#openstreetmap-landmarks), [Weather in the scene](Architecture-atmosphere#weather-in-the-scene).

**How to modify**

Keep one request at a time and the caches. Document a new endpoint in `docs/sources.md` and in the desktop CSP (`connect-src`).

**Add a landmark kind.**

1. Extend the kinds in `osm/landmarks.ts`.
2. Add it to `LABEL_KINDS` in `overlay/settings.ts`.
3. Add its labels to the i18n files.

**Add a kind of record.**

1. Add it to `RECORD_KINDS` and detect it in `detectRecords` (`import/records.ts`).
2. Write its value in `recordValueText`.
3. Add its `landmarks.record.<kind>` name in the five languages.
4. Add a test on a synthetic track in `records.test.ts`.

**Tune the look.**

<table class="wide"><thead><tr><th>To change</th><th>Edit</th></tr></thead><tbody><tr><td>The shape and greens of the trees</td><td><code>scene/treeGeometry.ts</code> (<code>TREE_WIDTH_RATIO</code>). Keep a few dozen triangles per tree.</td></tr><tr><td>The height of the trees</td><td><code>TREE_HEIGHT_M</code> in <code>scene/forestPoints.ts</code>. Keep the placement deterministic: no <code>Math.random</code>.</td></tr><tr><td>The number of trees per device</td><td><code>maxTrees</code> in <code>core/deviceBudget.ts</code></td></tr><tr><td>How far trees are drawn</td><td><code>FOREST_FAR_M</code> in <code>ForestLayer.tsx</code>. The cost grows with its square.</td></tr><tr><td>The width of line rivers</td><td><code>LINE_WIDTH_M</code> in <code>osm/water.ts</code></td></tr><tr><td>The shape of the river ribbon</td><td><code>scene/riverStrip.ts</code> (<code>STRIP_STEP_M</code>, <code>EDGE_FADE</code>)</td></tr><tr><td>The look of the glaciers</td><td><code>fragmentGlacier</code>, <code>GLACIER_OPACITY</code>, <code>STEEP_OPACITY</code> in <code>scene/glacierMaterial.ts</code>. What is kept: the constants of <code>osm/glacier.ts</code>.</td></tr></tbody></table>

<a id="d-export"></a>
### The export pipeline

**What.** Produces an MP4 or WebM video (16:9, 9:16, 1:1, 4:5, 21:9, 720p to 4K, 24, 30 or 60 fps), a PNG or JPEG still, a folder of numbered PNG images, the overlay alone on a transparent background, several formats in one go, one film per track, and the poster.

**Key idea.** The export never plays in real time. It walks a list of frames, and each frame waits until its terrain is final. A slow computer gives the same film, later.

1. **Start.** `ExportPanel` builds an `ExportRequest` and calls `useExportStore.getState().start(request)`. The destination file is chosen from the click (`chooseVideoDestination`), so the website's file picker still has the user gesture.
2. **Schedule.** `ExportController`, mounted in the canvas, runs `runExport`. `buildFrameSchedule` gives the progress of each frame, `buildFrameTimes` its film time (one second held at the start, two at the end). Playback pauses, `frameloop` becomes `'never'`, the renderer takes the video size at pixel ratio 1.
3. **Render a frame.** `filmClock.stateAt(time)`, then the motion-blur sub-frames (`shutterSamples`). `renderSettledFrame` updates the layers without drawing (`advance(false)`) until the engine reports no pending visible tile, then draws once (`advance(true)`). After 5 minutes of waiting, the export stops and names the tile (`tileFailureMessage`). `composeFrame` draws the WebGL canvas and the overlay into an `OffscreenCanvas`.
4. **Encode.** `session.addFrame(i)` hands the frame to the encoder: `createVideoEncoder` (WebCodecs through mediabunny) or `createNativeVideoEncoder` (Rust and ffmpeg). Encoding overlaps the render of the next frame. A held frame reuses the previous image when nothing moves with time.
5. **Finish.** `session.finish()` closes the file: streamed to disk when the platform allows, else built in memory and downloaded. Everything is restored on success, error or cancel. The state goes `rendering → finalizing → done | error | canceled` in `export/store.ts`. Ended renders go to a history (`history.ts`, `historyStore.ts`).

- **Quality tiers** (`qualityTier.ts`): « Standard / Haute / Maximale » set the bitrate (`QUALITY_BITS_PER_PIXEL` in `encoder.ts`) and how much the costly effects are computed at export time. The project is never rewritten.
- **Formats for platforms** (`PLATFORM_PRESETS` in `schedule.ts`): a chip sets proportions, size, frame rate and H.264 (`withPlatformPreset`, one undo step). It stays lit while the settings match (`platformPresetOf`). A phone or tablet still caps the size.
- **« Marges de sécurité »** (`video.margins`, ticked by a preset): the overlay keeps 5 % from each edge and, in 9:16 and 4:5, stays out of what the feeds cover. Without it, elements move to 2 % of the edge (`EDGE_MARGIN`).
- **File name**: `video.nameTemplate` is a template such as `{project}-{format}`, with six words: `{project}`, `{track}`, `{format}`, `{resolution}`, `{fps}`, `{date}` (`expandNameTemplate`). Empty means the track's name.
- **Folder**: the desktop dialog opens on the folder of the last film (`openflyover.lastFilmFolder`). « Ouvrir le dossier » shows the file in the file manager (`Platform.revealFile`).
- **Render-time estimate** (`history.ts`: `rateFromHistory`, `estimateRenderSeconds`): the summary shows « ≈ … d'export ». The speed comes from the films of this session, else from the last complete film of the history.
- **Loudness** (`film/loudness.ts`, « Normaliser le volume », off by default): `normaliseLoudness` measures the mix in LUFS (ITU-R BS.1770), brings it to −14, −16 or −23 LUFS (at most +15 dB), then a limiter keeps the peaks under −1 dB. The preview is not normalised.
- **AV1** (MP4): offered only where the device can encode it. « Automatique » never picks it.
- **Image sequence** (`sequenceEncoder.ts`, `ExportRequest.sequence`): writes `name_00001.png`, `name_00002.png` and so on into a chosen folder. No sound, no held seconds. A cancel keeps the images written. A held frame writes the previous bytes again (`repeatFrame`). It plays the part of a video session (`VideoEncodeSession`, `SessionCodec`), so `runExport` does not change.
- **ProRes is not offered**: WebCodecs cannot encode it.
- **Batch** (`batch.ts`, `trackFilms.ts`): « Plusieurs formats » and « Un film par trace » run jobs one after another through the same store. `cliRender.ts` does the same from the desktop command line.
- **Render queue** (`queue.ts`, `src/ui/RenderQueue.tsx`, « File d'exports »): renders several projects in a row.

  - An item holds the text of `serializeProject` taken when it was added, its formats and a status.
  - `runQueue` (pure) picks the next item. `runRenderQueue` opens each snapshot, renders it with `runBatch` and puts the open project back.
  - The queue lives in the platform `storage` (`openflyover.renderQueue.v1`). Snapshots over about 1 MB are not kept after closing.
- **Resumable export** (`src/export/resume/`): the web video export keeps its encoded packets on the device.

  - One chunk per GOP and a manifest, in the origin private file system (`storage.ts`).
  - After an interruption, `ui/ResumeOffer.tsx` offers to take the export up from the last stored key frame.
  - A stored export older than 3 days is deleted (`RESUME_MAX_AGE_MS`).
  - Design: [docs/architecture/desktop-mobile.md « Resumable export »](Architecture-desktop-mobile#resumable-export-exportresume).
- **Hidden page** (`wait` in `capture.ts`): a hidden tab gets its timers once a second. `wait` then uses a worker timer or `MessageChannel` turns. A page the system puts to sleep still stops.
- **Phone safety** (`guard.ts`): screen kept on, a flag in `sessionStorage` to report an export the browser killed, breadcrumbs of the steps. `diagnostic.ts` builds a report kept in French (`withLanguage('fr', …)`), because it is pasted into bug reports.
- **Poster** (`src/poster/`): a pure layout (`layout.ts`) and a drawing function (`draw.ts`), fed by `export.ts` with a 3D still.

**Where to look**

- Code: `src/export/` (start with `ExportController.tsx` and `capture.ts`), `src/ui/ExportPanel.tsx`, `src/film/loudness.ts`, `src/poster/`, `src-tauri/src/video.rs`.
- Tests: `src/export/*.test.ts` (encoder and network faked), `src/export/resume/*.test.ts`, `src/film/loudness.test.ts`, e2e scenarios « export » and « historique » (a real 320 × 180 film).
- Design: [Video export](Architecture-export#video-export), [Export quality tiers](Architecture-atmosphere#export-quality-tiers--qualité-dexport-), [Poster](Architecture-export#poster).

**How to modify**

- [Recipe: add an export format](#recipe-export).
- Do not make a frame depend on the previous one.
- When you add something that moves with time, declare it « timed » in the export loop (`sceneMovesWithTime` and the `timed` test in `runExport`). Otherwise held frames do not redraw it.
- Give a wait that is not a tile a limit: wrap it in `within` with an entry of `STEP_LIMIT_MS`.

<a id="d-project"></a>
### Project persistence and migration

**What.** One self-contained file holds every setting, the tracks and the media.

**Key idea.** Settings are handled *generically* over the keys of `DEFAULT_SETTINGS`. A new setting is saved, validated and restored without editing the persistence code.

- **Document** (`project/document.ts`): `PROJECT_FORMAT = 'openflyover-project'`, `PROJECT_VERSION = 8`. `serializeProject(state, name, media)` writes tracks column by column and settings as they are. `parseProject(text)` returns a `LoadedProject` with `warnings`.
- **Validation**: `sanitizeSettings(raw, base)` takes each key of `DEFAULT_SETTINGS` from the file when it has the same shape as the default (`sameShape`) and passes its check in `SETTING_CHECKS` (enums, catalogue ids, ranges). Otherwise the default is used and the key is listed as invalid: a warning, never a failure.
- **Upgrades**: `SETTING_UPGRADES` fills in fields added since a project was saved (`withCameraDefaults`, `withOverlayDefaults`).
- **Migrations**: `MIGRATIONS[n]` upgrades a document from version n to n + 1. `migrateProject` runs the chain and refuses a newer version. There are seven today (1 to 8). [`docs/project-format.md`](Project-format) describes each version. `project/frozen.test.ts` opens one frozen file per version.
- **File container** (`project/file.ts`): `.opnflvr` is an 8-byte header (the ASCII signature `OPNFLVR` and a version byte: 1 gzip, 2 plain) followed by the JSON text, compressed with `CompressionStream`. Older `.json` projects have no signature and are read as they are.
- **Apply** (`project/apply.ts`): `applyProject` replaces tracks, settings, media and playback speed, then fits the camera. Opening is refused during an export.
- **Undo** (`project/history.ts`): `createHistory` watches `settings` snapshots and keeps, for each step, the keys that changed. Changes to the same keys within 400 ms merge (`COALESCE_MS`). It keeps 100 steps (`HISTORY_LIMIT`). `transaction(fn)` groups several changes. `beginGesture` keeps one step open.
- **Presets** (`project/presets.ts`): named sets of settings under the key `openflyover.presets.v1`, by scope (`PRESET_SCOPES`: tout, carte, trace, habillage, prise-de-vue). They go to another device as one JSON file (`serializePresets`, `parsePresetsFile`, `mergePresets`).
- **« Mes projets »** (`platform/projectLibrary.ts`): projects kept inside the app (Cache Storage on the web, files on the desktop), saved automatically (`installLibraryAutosave` in `ui/library.ts`).

**Where to look**

- Code: `src/project/`, `src/ui/projectActions.ts`, `src/ui/library.ts`, `src/platform/projectLibrary.ts`.
- Tests: `src/project/*.test.ts` (`legacy.test.ts`, `frozen.test.ts`), e2e scenario « projet » (save and reopen in a fresh page).
- Design: [Project](Architecture-data#project).

**How to modify**

- **A new setting**: [recipe](#recipe-setting).
- **A change of shape of a setting** (rename a field, split an object):

  1. Write a `SETTING_UPGRADES` entry so old files still load.
  2. Keep the old shape in a test (`legacy.test.ts`).
- **A change no upgrade can express**:

  1. Raise `PROJECT_VERSION` and add a `MIGRATIONS` entry.
  2. Add a frozen file of the old version.
  3. Follow the steps of `docs/project-format.md`.

<a id="d-i18n"></a>
### Internationalisation

**What.** The interface and the texts drawn into films and posters exist in five languages: French (the reference and default), English, Spanish, Italian and German. The user guide exists in English and French only.

**Key idea.** French *defines the type*: `Messages = Widen<typeof fr>`. Every other language is typed `Messages`, so a missing or extra key is a compile error. `MessageKey` makes a typo in a key one too.

- **Files**: `src/i18n/<language>/<domain>.ts` for `fr`, `en`, `es`, `it`, `de`. 34 domains (`topbar`, `timeline`, `inspector`, `export`, `news` and others), gathered by the `index.ts` of each folder. A key is `domain.key`.
- **Plurals**: a message is a string, or `{ one, other, … }` forms picked by `vars.count` through `Intl.PluralRules`.
- **Runtime** (`i18n/index.ts`): `t(key, vars?)` fills `{name}` placeholders. `useT()` re-renders a component when the language changes. `withLanguage(code, fn)`. `tRich` (`rich.tsx`) for messages that contain React nodes.
- **Loading**: French is bundled. `loadLanguage(code)` fetches another language when first needed, and before the first render for the language in use.
- **Formats**: numbers, dates and lists go through `i18n/format.ts` and `ui/format.ts`, never `toLocaleString('fr-FR')`.
- **Label tables at module level** use getters (`get label() { return t('…') }`), so they follow the language.
- **The language preference** is a device preference (`usePreferences`), applied by `installLanguage()` from `main.tsx` only. Tests stay French. A first run follows the first browser language the app offers.
- **Not translated**: user data, OpenStreetMap names, developer-only text (console, diagnostic report, command-line output, web manifest, service worker).

**Where to look**

- Code: `src/i18n/`. Rules and terminology table: [docs/architecture/interface.md « Internationalisation »](Architecture-interface#internationalisation).
- Tests: `src/i18n/i18n.test.ts` (key and placeholder parity), `format.test.ts`, `src/ui/LanguageMenu.test.tsx`, e2e « langue ».

**How to modify** [Recipe: add a translation key or a language](#recipe-i18n).

State: see [State management](#state) in section 03.

<a id="d-errors"></a>
### Errors, time limits and retries

**What.** What the app does when something fails: a crash in a part of the screen, an error nobody caught, a server that does not answer.

**Key idea.** A failure stays local and visible. Nothing waits without a limit.

- **Last resort** (`src/ui/ErrorBoundary.tsx`): the boundary around the whole app (`main.tsx`) shows a card with a save button instead of a white screen.
- **Error zones**: with the `zone` prop, the same component wraps one part of the shell: the 3D view, the side panel, the inspector, the export drawer. A crash shows a line in its place, with « Réessayer » (mounts the zone again). The rest stays usable.
- **Global error toasts** (`src/ui/errorToasts.ts`, `installErrorToasts()` in `main.tsx`): an unhandled promise rejection or an exception outside a render shows one message over the view, at most one every 5 s (`QUIET_MS`). The console still gets the error.
- **Chunk of an older build** (`isChunkLoadError`): after a release, code that can no longer be fetched offers « Recharger ». The page never reloads by itself: the project may hold unsaved work.
- **Failed fetches** are tried again: see [Weather and OpenStreetMap data](#d-data).

<table class="wide"><thead><tr><th>Limit</th><th>Value</th><th>Constant</th></tr></thead><tbody><tr><td>Track file size</td><td>64 MB</td><td><code>MAX_TRACK_FILE_BYTES</code> in <code>src/import/index.ts</code></td></tr><tr><td>Tile request: the answer, the whole request</td><td>8 s, 30 s</td><td><code>TILE_ANSWER_TIMEOUT_MS</code>, <code>TILE_REQUEST_TIMEOUT_MS</code> in <code>src/terrain/fetch.ts</code></td></tr><tr><td>Tile worker answer</td><td>30 s</td><td><code>WORKER_ANSWER_TIMEOUT_MS</code> in <code>src/terrain/tileWorker.ts</code></td></tr><tr><td>Weather request</td><td>30 s</td><td><code>WEATHER_REQUEST_TIMEOUT_MS</code> in <code>src/weather/openMeteo.ts</code></td></tr><tr><td>Strava request</td><td>30 s</td><td><code>STRAVA_REQUEST_TIMEOUT_MS</code> in <code>src/strava/api.ts</code></td></tr><tr><td>Elevation at import</td><td>15 s</td><td><code>AUTO_ELEVATION_TIMEOUT_MS</code> in <code>src/terrain/elevation.ts</code></td></tr><tr><td>Export steps other than tiles</td><td>30 s to 5 min</td><td><code>STEP_LIMIT_MS</code> in <code>src/export/ExportController.tsx</code></td></tr></tbody></table>

**Where to look** `src/ui/ErrorBoundary.tsx`, `src/ui/errorToasts.ts`, `src/state/retry.ts`, `src/ui/StatusBar.tsx` (`FetchChips`). Tests: `src/ui/ErrorBoundary.test.tsx`.

**How to modify**

1. **A new part of the shell**: wrap it in `<ErrorBoundary zone>`.
2. **A new request**: give it a time limit with an `AbortController`, as `weather/openMeteo.ts` does, and export the constant.
3. **A new fetched layer**: give it a status store, add its chip to `FetchChips`, and ask again when `useRetryStore`'s `tries` changes.

<a id="day-to-day"></a>
## Day-to-day: install, run, test, release, debug

<a id="install"></a>
### Install the prerequisites

<table class="wide"><thead><tr><th>You need</th><th>For</th><th>Notes</th></tr></thead><tbody><tr><td>Git and a terminal</td><td>everything</td><td>Any OS.</td></tr><tr><td>Node.js 24 (it brings npm)</td><td>development, tests, build</td><td>CI uses Node 24. The project's notes use <strong>nvm</strong> under WSL and <strong>fnm</strong> on Windows (<a href="Contributing">CONTRIBUTING « Set up »</a>).</td></tr><tr><td>A recent Chrome or Edge</td><td>running the app and the video export</td><td>WebGL 2 and WebCodecs.</td></tr><tr><td>A graphics card</td><td>judging smoothness and export speed</td><td>Without one the browser renders in software: everything works, slowly. See <a href="#manual-checks">Manual checks</a>.</td></tr><tr><td>Internet</td><td>tiles, weather, landmarks, the e2e tests</td><td>The app downloads terrain and photos from open services.</td></tr><tr><td>Rust (stable ≥ 1.95) and system libraries</td><td>the desktop app only</td><td>Windows: Visual Studio C++ Build Tools. macOS 11+: <code>xcode-select --install</code>. Linux (Ubuntu 22.04, Debian 12 or newer): <code>sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev</code>. Details: <a href="Deploying">docs/deploying.md</a>.</td></tr><tr><td>ffmpeg</td><td>video export from the Linux desktop app</td><td><code>sudo apt install ffmpeg</code>.</td></tr><tr><td>Playwright WebKit</td><td><code>npm run e2e:webkit</code></td><td><code>npx playwright install webkit</code>, once.</td></tr></tbody></table>

*first run*

```
git clone https://github.com/OpenFlyOver/openflyover.git
cd openflyover
npm ci          # install exactly package-lock.json
npm run dev     # http://127.0.0.1:5173, click « Essayer avec l'exemple »
```

<a id="commands"></a>
### The commands

<table class="wide"><thead><tr><th>Command</th><th>What it does</th></tr></thead><tbody><tr><td><code>npm run dev</code></td><td>Vite dev server on <code>127.0.0.1:5173</code>, hot reload. The service worker is not registered in development.</td></tr><tr><td><code>npm run build</code></td><td><code>tsc -b</code> (type check of the app and of <code>vite.config.ts</code>), then <code>vite build</code> into <code>dist/</code>.</td></tr><tr><td><code>npm run preview</code></td><td>Serves <code>dist/</code> on <code>localhost:4173</code>: the place to test the production build and the service worker.</td></tr><tr><td><code>npm test</code></td><td><code>vitest run</code>: all unit tests once. <code>npx vitest run --maxWorkers=1</code> is steadier on a busy machine.</td></tr><tr><td><code>npm run coverage</code></td><td>The same with V8 coverage (<code>coverage/coverage-summary.json</code>). CI publishes the line coverage as the README badge on pushes to master.</td></tr><tr><td><code>npm run typecheck</code></td><td><code>tsc --noEmit -p tsconfig.app.json</code>.</td></tr><tr><td><code>npm run lint</code></td><td><code>oxlint</code> with <code>.oxlintrc.json</code>: <code>rules-of-hooks</code> is an error, <code>only-export-components</code> a warning.</td></tr><tr><td><code>npm run format</code></td><td><code>oxfmt</code> with <code>.oxfmtrc.json</code> (160 columns, no semicolons, single quotes) over <code>src</code>, <code>e2e</code> and <code>scripts</code>. CI runs <code>npm run format:check</code>.</td></tr><tr><td><code>npm run e2e</code></td><td>End-to-end scenarios in a headless Chromium (<code>e2e/run.mjs</code>, puppeteer-core). It serves the live source.</td></tr><tr><td><code>npm run e2e:webkit</code></td><td>A short smoke test in Playwright WebKit at the size of an iPhone (<code>e2e/webkit.mjs</code>).</td></tr><tr><td><code>npm run tauri:dev</code>, <code>tauri:build</code></td><td>Desktop app in development, or built with installers (<a href="#rust-build">Rust part</a>).</td></tr><tr><td><code>npm run notices</code></td><td>Regenerates <code>THIRD_PARTY_NOTICES.md</code> and the installer licence pages. Licences already listed are reused. New crates are asked of crates.io, one a second (cache: <code>scripts/notices-cache.local</code>).</td></tr><tr><td><code>npm run icons</code></td><td>Regenerates every icon (web app and desktop app) from <code>src-tauri/icons/source/</code>.</td></tr><tr><td><code>npm run installer-assets</code></td><td>Regenerates the installer images in <code>src-tauri/installer/</code> with a headless Chromium (<code>OPENFLYOVER_CHROME</code> if not found).</td></tr><tr><td><code>node scripts/check-user-guides.mjs</code></td><td>Checks that the English and French user guides have the same sections, anchors and pictures.</td></tr><tr><td><code>node scripts/check-bundle-size.mjs</code></td><td>After a build: fails when the first screen exceeds its gzip budget.</td></tr></tbody></table>

Before every commit ([CONTRIBUTING « Conventions »](Contributing)):

- Types, lint and tests are green.
- One commit per feature, with a prefix: `feat(ui):`, `fix(osm):`, `docs:`, `build:`, `chore(release):`.
- After a change to the interface, the 3D view or the export: the [phone checks](#manual-checks), by hand.

<a id="unit-tests"></a>
### Unit tests (Vitest)

A **unit test** calls one module with known inputs and checks the output. **Vitest** is the runner (like JUnit or pytest), configured in the `test` block of `vite.config.ts`. `npx vitest run` counts about 4,000 tests in about 250 files.

- **Where**: `src/**/*.test.ts` and `*.test.tsx`, next to the module. Not always under its name: the tests of `scene/trackLineSet.ts` are in `TrackLines.test.tsx`. Search with `grep -rln functionName src --include='*.test.*'`.
- **Environment**: `node` by default. A file that needs the DOM starts with `// @vitest-environment jsdom`. CSS is stubbed out, except `fonts.css`.
- **Pool**: one isolated worker thread per file (`pool: 'threads'`). Default timeout 30 s.
- **Language**: tests run in French and assert the French texts.
- **Isolation**: pure modules take plain values. The terrain engine takes its dependencies as an argument (`EngineDeps`). Network and the video encoder are faked. Tauri's `invoke` is injectable. Stores are reset in `beforeEach` (`resetAppStore()`).
- **One file or one test**: `npx vitest run src/film/clock.test.ts`, `npx vitest run -t "addTracks"`, or `npx vitest` for watch mode.
- **A long test on purpose**: `src/flyover/filmAudit.test.ts` replays the opening and closing shots of the camera presets on three invented terrains at 30 frames a second. It fails on a jolt, a camera too close to the ground or a marker out of the frame. Run it before and after a camera change.
- **Not tested automatically**: how the 3D rendering looks, sound, export speed on a real GPU. See [Manual checks](#manual-checks).

**Reading a failing test**

1. Read the first `FAIL` block: the file, the test title, the diff (`- Expected` / `+ Received`), the line of the failing `expect`.
2. Run only that file until it passes, then the whole suite.
3. Vitest strips types. For type errors, run `npm run typecheck`.
4. A test that passes alone and fails in the suite: look for state in a module-level store or variable that the test did not reset.
5. A timing failure under load: retry with `--maxWorkers=1`. Give a slow test an explicit timeout.
6. Do not loosen a test before you know whether the code or the test is wrong.

<a id="e2e"></a>
### End-to-end tests

Two runners, both in `e2e/`. Each starts its own Vite server on the source tree as it is.

#### `npm run e2e` (`e2e/run.mjs`)

- Launches a headless Chromium through `puppeteer-core`, with a software GPU (SwiftShader).
- Its Vite server takes a free port from 5280, with no file watching and no hot reload.
- Runs **20 scenarios**, one after the other, in the same page.
- Fails on a console or page error that is not network noise (`ALLOWED_ERRORS`).
- Screenshots of failed scenarios and downloaded files stay in a temporary folder, printed at the end.

<table class="wide"><thead><tr><th>Environment variable</th><th>Effect</th></tr></thead><tbody><tr><td><code>OPENFLYOVER_CHROME</code></td><td>Path of a Chromium or Chrome executable. The default is a Linux Playwright path (<code>~/.cache/ms-playwright/…</code>). On Windows or macOS, set it: <code>C:\Program Files\Google\Chrome\Application\chrome.exe</code> (PowerShell: <code>$env:OPENFLYOVER_CHROME = '…'</code>). Use a UTF-8 locale: the « projet » scenario checks a file name with accents.</td></tr><tr><td><code>OPENFLYOVER_E2E_SKIP_EXPORT=1</code></td><td>Skip the export scenario (the slowest: it needs the tile servers).</td></tr><tr><td><code>OPENFLYOVER_E2E_GPU=1</code></td><td>Use the real graphics card, for a quicker local run. On WSL also set <code>MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA GALLIUM_DRIVER=d3d12 LD_LIBRARY_PATH=/usr/lib/wsl/lib</code>.</td></tr><tr><td><code>OPENFLYOVER_E2E_ONLY=a,b</code></td><td>Run only the scenarios whose id is listed.</td></tr></tbody></table>

Scenario ids (the `SCENARIOS` array): `accueil`, `onglets`, `langue`, `diagnostic`, `couleur`, `reglage-repli`, `qualite-export`, `image-cle`, `timeline`, `inspecteur`, `menus`, `heure`, `cartes`, `cles-etiquettes`, `reperes`, `region`, `projet`, `export`, `historique`, `mobile`.

- **Quick run**: `OPENFLYOVER_E2E_SKIP_EXPORT=1 npm run e2e`.
- **In CI** (`e2e.yml`): on every pull request without the export scenario (not a required check), and with it on pull requests from a `release/` branch and by hand (`gh workflow run e2e.yml --ref <branch>`). Run it yourself before a large interface change.
- **Selectors**: a scenario selects by role, label or `data-testid` (`tab-trace`, `tab-panel-…`, `timeline-block`). Keep those attributes when you edit a component.

#### `npm run e2e:webkit` (`e2e/webkit.mjs`)

- A smoke test in Playwright WebKit, the engine of Safari, at the size of an iPhone.
- It opens the sample and checks what the engine refuses: a black terrain, a page that zooms on a field, a toast off the screen.
- CI runs it on every pull request (`ci.yml`, job `webkit`).
- WebKit on a computer is not Safari on a phone. The phone checks below stay.

<a id="manual-checks"></a>
### Manual checks on a real machine

No automatic test looks at the picture, the sound or the speed. Two rules:

- **Phones, after every change** that touches the interface, the 3D view or the export: the first row below, by hand, on an iPhone and an Android phone.
- **Before a release** that touches rendering, export, the timeline or the desktop app: the rows of the area you changed, on a computer with a real graphics card.

Set-up:

- Chrome or Edge, then Firefox for the fallbacks, with the console open. No red error is expected.
- At the end of an export, the `[export]` line of the console gives the times (rendering, waiting for tiles, encoding).
- Test files: a timestamped GPX, FIT, IGC or KML track, a track without times, JPEG photos with GPS, an MP4 of the same outing, a 3-minute MP3, a track file larger than 64 MB.
- Write what you find in the pull request or the issue.

<table class="wide"><thead><tr><th>Area</th><th>Check</th></tr></thead><tbody><tr><td>Phones, after every change</td><td>On an iPhone (Safari) and an Android phone (Chrome), about five minutes each.
        <ol><li>Open the site in a private tab and tap « Essayer avec l'exemple ». The terrain shows its photos within a few seconds and the film plays.</li><li>Tap the project name. The page does not zoom.</li><li>Trigger a toast (delete the track, then « Annuler »). It is whole on screen, above the tab bar.</li><li>Open each tab of the bottom bar. Drag the sheet up and down. Close it with ✓.</li><li>Turn the phone to landscape and back. Nothing is cut off.</li><li>In the editor, add a text on the timeline and move it with a finger.</li><li>« Exporter » a 5 s film at 720p. It finishes, and the file is saved or shared.</li><li>Put the tab in the background for ten seconds during an export. The export goes on, or says why it stopped.</li></ol></td></tr><tr><td>Phones, limits</td><td><ul><li>On an iPhone-class device (4 GB), a 5 s film at 720p without clouds, shadows or atmosphere finishes. Turn the options back on one by one to find what kills the tab.</li><li>After a crash, the next start shows « Le dernier export a été interrompu » with « Détails ».</li><li>The diagnostic report (« Réglages » › « Diagnostic ») names the step. « Export de test sans encodage » tells an encoder problem from a render problem.</li></ul></td></tr><tr><td>Export</td><td><ul><li>A 60 s film in 1080p 30 fps finishes in a sensible time. 4K, 9:16 and 1:1 are not cut off.</li><li>Direct write to disk (Chrome, Edge) gives an MP4 that VLC and an editor read with the right duration. A <code>.webm</code> name gives a WebM.</li><li>Cancelling, or closing the save dialog, leaves no file.</li><li>Firefox exports in memory and warns above about 1.5 GB.</li><li>Frames are identical from one export to the next, with clouds, shutter blur and the three export qualities.</li><li>Stills, batch render, one film per track, posters and the flat map work.</li><li>The platform chips set the format they name.</li><li>With « Normaliser le volume », a player that measures loudness reads the chosen LUFS.</li><li>« Séquence d'images PNG » writes numbered files in the chosen folder.</li><li>Desktop: « Ouvrir le dossier » opens the folder of the finished file.</li></ul></td></tr><tr><td>Terrain while exporting</td><td><ul><li>On a fast, low flight over mountains with a fresh profile, play the file frame by frame: no image with coarser terrain than the next, no grey tile, no hole.</li><li>On a throttled network, the export slows down (« attente des tuiles » grows) and captures no half-loaded view.</li></ul></td></tr><tr><td>Sound</td><td><ul><li>Music in sync at ×1, ×2 and ×0.5, fades audible.</li><li>Exported sound in sync from start to end (AAC in MP4, Opus in WebM).</li><li>« Caler sur le rythme » finds the tempo of three real songs and says « trop incertain » on one without a beat.</li><li>Video clips keep their sound in sync and the music lowers under them.</li></ul></td></tr><tr><td>Preview smoothness</td><td><ul><li>The sample plays in every camera style with no stutter and no hole in the terrain.</li><li>Atmosphere, shadows, clouds and water keep an acceptable frame rate.</li><li>A still view drops the GPU load to almost nothing.</li><li>The opening and closing « Depuis la région » have their terrain loaded in time.</li><li>A long track without elevation flies without jumps.</li></ul></td></tr><tr><td>Express path</td><td><ul><li>In « Débutant », import a track into an empty project: the « Standard » film is made and stays paused.</li><li>« Mon film »: the length, the format, the style and the activity change the film.</li><li>« Personnaliser » opens the editor on the same film.</li></ul></td></tr><tr><td>Timeline and keyframes</td><td><ul><li>Drag a stop, stretch a text from both edges: one Ctrl+Z undoes the gesture.</li><li>Ctrl + click picks several blocks. Ctrl+C and Ctrl+V copy and paste them. Shift+Delete closes the gap.</li><li>I and O mark a work area that the preview loops in.</li><li>A folded or locked lane stays so after a reload.</li><li>The opening title and the closing card can be dragged anywhere.</li><li>Speed sections (×2 then ×0.5) accelerate without stutter.</li><li>Keyframes follow the view when it is moved with the mouse.</li><li>Texts, photos and videos follow the route when a section is slowed down.</li></ul></td></tr><tr><td>Interface</td><td><ul><li>Widths 1440, 1280 and 1000 px: the panel, the inspector, the export drawer and the timeline bar keep their layout.</li><li>The interface is locked during an export.</li><li>Toasts, a file dropped anywhere, project save and reopen with texts, photos, videos and music.</li></ul></td></tr><tr><td>Errors</td><td><ul><li>Cut the network: the status bar shows the failed layers. Restore it: they load again without a reload.</li><li>Import a track file over 64 MB: it is refused with a message.</li></ul></td></tr><tr><td>Offline</td><td><ul><li>Prepare the sample at 2 km, cut the network, reload: view and export have no hole in the corridor.</li><li>Deleting the pack makes tiles come from the network again.</li></ul></td></tr><tr><td>Desktop app</td><td><ul><li>Windows: <code>npm run tauri:dev</code>, then <code>npm run tauri:build</code> and install the result. Window, map, weather and landmarks load. The system dialogs work. Video export goes to disk. Offline packs and « Mes projets » survive a restart.</li><li>Linux: <code>cargo test</code> in <code>src-tauri/</code>. Without ffmpeg the drawer says so and stills work. With it: MP4 export with music, a cancel leaves no <code>ffmpeg</code> process, the AppImage finds ffmpeg.</li></ul></td></tr><tr><td>Imagery</td><td><ul><li>Import a track in Spain, Czechia, the Netherlands, Luxembourg, NRW, Bavaria, Austria, Japan and the United States: its country's photos are picked, tiles load, the credit line shows.</li><li>Elsewhere: Esri World Imagery, with its caution.</li><li>EOX, picked by hand, shows its « distant views » hint and puts the camera in « Satellite » (<code>chooseImagerySource</code>).</li><li>Esri is never offered in an offline pack.</li></ul></td></tr><tr><td>Updates</td><td>Desktop only, from a build made with the update key, with an older version installed.
        <ul><li>The OpenFlyover menu (the logo) › « À propos et mises à jour » › « Rechercher une mise à jour » finds the new release and shows its notes.</li><li>« Installer et redémarrer » installs and restarts.</li><li>The flags of the language menu are drawn on Windows.</li></ul></td></tr><tr><td>Strava</td><td>With your own Strava application (strava.com/settings/api), on the site (callback domain <code>localhost</code>, then the hosted host) and on the desktop app: connect, search, import two activities, the refusal and cancel messages, an expired token renewed silently.</td></tr></tbody></table>

<a id="ci"></a>
### Continuous integration

<table class="wide"><thead><tr><th>Workflow (<code>.github/workflows/</code>)</th><th>When</th><th>What</th></tr></thead><tbody><tr><td><code>ci.yml</code> « CI »</td><td>pull requests, push to <code>master</code></td><td>Jobs in parallel. <code>lint</code>: oxlint, paths that differ only in casing, <code>check-user-guides.mjs</code>. <code>test</code>: unit tests (coverage on master). <code>webkit</code>: <code>npm run e2e:webkit</code>. <code>build</code>: type check, Vite build, <code>check-bundle-size.mjs</code>. <code>types-os</code>: <code>tsc -b</code> on Windows and macOS. <code>rust</code>: <code>cargo test --locked</code>, only when <code>src-tauri</code> or <code>ci.yml</code> changed. <code>badge</code> (master): the coverage percentage for the README badge.</td></tr><tr><td><code>e2e.yml</code> « E2E »</td><td>every pull request (without the export); pull requests from a <code>release/</code> branch and manual (with it)</td><td><code>npm run e2e</code>. A failed run keeps the screenshots as an artifact.</td></tr><tr><td><code>pages.yml</code> « Website »</td><td>push to <code>master</code>, manual</td><td>Builds with <code>BASE_PATH=/&lt;repo name&gt;/</code> and deploys <code>dist/</code> to GitHub Pages (<code>https://openflyover.github.io/openflyover/</code>), with the user guides under <code>docs/</code>. One-time setting: Pages source « GitHub Actions ».</td></tr><tr><td><code>release-pr.yml</code> « Release pull request »</td><td>push to <code>master</code> that changes a lock file, manual</td><td>When a shipped dependency changed, opens the pull request <code>release/X.Y.Z</code> of the next patch version: version bumped, changelog section, licences regenerated.</td></tr><tr><td><code>release-tag.yml</code> « Release tag »</td><td>a merged pull request from a <code>release/</code> branch</td><td>Tags the merge commit <code>vX.Y.Z</code> and starts <code>desktop.yml</code>.</td></tr><tr><td><code>desktop.yml</code> « Desktop installers »</td><td>tag <code>v*</code>, manual</td><td>Builds the installers on Windows, macOS and Ubuntu 22.04. With a tag: creates a draft release first and publishes it when all three succeed.</td></tr><tr><td><code>dependabot.yml</code> « Dependabot auto-merge »</td><td>pull requests opened by Dependabot</td><td>Turns on auto-merge (squash) for a minor or patch update, once the checks required on <code>master</code> are green. A major version stays open for a person (<a href="#recipe-upgrade">Upgrade a dependency</a>). So does the « rendering » group of <code>.github/dependabot.yml</code> (three.js, react-three-fiber, postprocessing, the Takram packages, mediabunny): run the e2e on its branch first.</td></tr><tr><td><code>security.yml</code> « Security »</td><td>pull requests, push to <code>master</code>, weekly, manual</td><td>CodeQL, <code>cargo-audit</code>, and a dependency review on pull requests.</td></tr><tr><td><code>links.yml</code> « Links »</td><td>weekly, manual</td><td>Dead links of the documentation, this handbook included.</td></tr><tr><td><code>wiki.yml</code> « Wiki »</td><td>push to <code>master</code> touching <code>docs/</code> or a root Markdown file, manual</td><td>Rebuilds the GitHub wiki from the documentation with <code>scripts/wiki.mjs</code>. Never edit the wiki by hand.</td></tr></tbody></table>

<a id="release"></a>
### Release procedure

A release gives a new version number to what is on `master`. The website shows the new version, installers for Windows, macOS and Linux are published on GitHub, and installed desktop apps can update. The last digit is for fixes, the middle one for features. `X.Y.Z` stands for the new number.

1. **Make sure master is green.** `git switch master`, `git pull`, `npm ci`, `npm run typecheck`, `npm run lint`, `npx vitest run --maxWorkers=1`, `npm run build`, `OPENFLYOVER_E2E_SKIP_EXPORT=1 npm run e2e`. For visual or export changes, the matching [manual checks](#manual-checks).

   **You should see** every command finish without an error. Then: `git switch -c release/X.Y.Z`.
2. **Write the changelog entry.** Rename `## Unreleased` in `CHANGELOG.md` to `## X.Y.Z (Month Year)`, one bullet per visible change.
3. **Add the « Nouveautés » entry.** A block first in `WHATS_NEW` (`src/ui/whatsNew.ts`), with its `news.vNN.*` messages in the `news.ts` of the five languages. `WhatsNewDialog.test.tsx` checks that every language has every text. Nothing ties the block to `package.json`, and nothing reminds you of it.
4. **Bump the version in five places.** `package.json` and `package-lock.json` (its two `version` fields): `npm version X.Y.Z --no-git-tag-version`. By hand: `version` in `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`, and the `openflyover` entry of `src-tauri/Cargo.lock` (a `cargo build` in `src-tauri/` refreshes it). The number shows in the diagnostic report and the about dialog through `__APP_VERSION__` (`vite.config.ts`).

   **Run** `git grep -n "X.Y.Z"` with the real number. **You should see** the five files and the changelog heading. `git grep -n "old number"` should find only mentions of the past. `cargo test --locked` passes: the lock file matches the manifest.
5. **Regenerate the licences** when a dependency changed since the last release: `npm run notices` (after `npm ci`). If an installer look changed: `npm run installer-assets`.
6. **Commit, push, open the pull request, merge.** Commit (`chore(release): X.Y.Z`) on the branch `release/X.Y.Z`, push, open the pull request, wait for CI (the e2e runs on it), merge. With another branch name, no tag is made and no installer is built.
7. **The rest is automatic.** Merging deploys the website (« Website », `pages.yml`). « Release tag » (`release-tag.yml`) tags the merge commit `vX.Y.Z` and starts « Desktop installers » (`desktop.yml`), which builds the installers on Windows, macOS and Ubuntu and publishes the release « OpenFlyover vX.Y.Z ». The release is published once Windows and Linux are built; if one of them fails, it stays a draft: re-run the failed job. GitHub macOS runners often wait or time out: macOS does not hold the release back, re-run its job later and it adds its installer to the same release.

   **You should see** the « Website » workflow run on `master`, and the site serve the new version a few minutes later.
8. **Check.** The Pages site loads the new version and shows the update prompt. The release page has the three installers, the `.sig` files and `latest.json`. The « Nouveautés » window shows the new entry.
9. **Measure the reference projects** (minor versions): follow [docs/benchmark.md](Benchmark) and put the results in the release pull request and in that page.

**Notes**

- A dependency update that changes what the app ships opens its own release pull request (`release-pr.yml`).
- Installers are unsigned unless the signing secrets are in the repository ([docs/installers.md](Installers), « Adding the certificates later »).
- Keep the private file of the update key safe: installed copies accept only packages signed with it. Leave the secret `TAURI_SIGNING_PRIVATE_KEY` in place ([docs/installers.md](Installers#automatic-updates-maintainer-setup)).

<a id="debug"></a>
### Debugging and performance

#### Tools

- **Browser developer tools** (F12 in Chrome or Edge):

  - *Console*: errors and the app's logs (`[export]` lines: render time, tile waits, encoder wait).
  - *Network*: tile, weather and Overpass requests. Look for 4xx, 5xx and a missing `Access-Control-Allow-Origin`.
  - *Sources*: your TypeScript, through source maps in development.
  - *Application*: `localStorage` (keys starting with `openflyover.`), Cache Storage, the service worker (« Update on reload », « Unregister »).
  - *Performance*: records a trace.
- **« Réglages » › « Diagnostic »**: « Afficher le rapport » opens the report (device, GPU, settings, no track names, in French). It also offers a test export without encoding.
- **Status bar**: the layers loading or failed and, on the desktop, memory and CPU.
- **Export history** (`export/history.ts`): for each past render, the time, where it went (render, tile preload, tiles, graphics card wait, composing, video frame, encoder wait, « autre ») and a summary of its settings.

#### Symptoms

<table class="wide"><thead><tr><th>Symptom</th><th>What to do</th></tr></thead><tbody><tr><td>Blank or white terrain</td><td>Network tab: a failing tile request, a source answering white tiles outside its coverage, or CORS. Try another imagery source.</td></tr><tr><td>The 3D view does not update</td><td>The scene renders on demand. Check <code>renderOnDemand.ts</code> (<code>wakeScene</code>, <code>sceneChanged</code>). A hand-made change of a three.js object may need <code>invalidate()</code> from <code>@react-three/fiber</code>.</td></tr><tr><td>Slow preview</td><td>Lower the cloud quality and the lens effects. Check the pixel ratio (<code>deviceBudget()</code>). Record a Performance trace and look at the <code>useFrame</code> callbacks.</td></tr><tr><td>An export fails or stops</td><td>Read the message (it names the tile and the server), the <code>[export]</code> lines and the diagnostic report. On a phone the tab may be killed for memory: <code>export/guard.ts</code> reports it at the next start.</td></tr><tr><td>A part of the screen shows an error line</td><td>An <a href="#d-errors">error zone</a> caught a crash. The console has the stack.</td></tr><tr><td>A bug only in production (service worker, base path, chunks)</td><td><code>npm run build &amp;&amp; npm run preview</code>. For a sub-path deploy, build with <code>BASE_PATH=/x/</code>.</td></tr><tr><td>A bug only on the desktop</td><td><code>npm run tauri:dev</code> and <code>cargo test --locked</code> in <code>src-tauri/</code>. A host missing from the CSP, or a missing capability, fails with at most a console error in the web view.</td></tr></tbody></table>

#### A camera jump, or a camera too close to the ground

Replay the film with `auditFilmCamera` (`src/flyover/filmAudit.ts`). It places the camera frame by frame (30 a second) and lists the problems with their time: *jolt*, *low* (closer to the ground than `MIN_TERRAIN_CLEARANCE_M`), *marker-out*. It runs from a test.

1. Write down the track, the opening and closing shots, the camera preset and the film time of the jump.
2. In a throwaway test file next to `filmAudit.test.ts`, build the path (`trackPathOf`), the clock (`filmClockFor`) and a terrain height function like the ones of that test (`steepSampler`, `hillySampler`).
3. Print `auditFilmCamera(path, clock, frame, sample, options, { fromS, toS })` and run it with `npx vitest run path/to/file --silent=false`. Each issue has a `kind`, a `startS`, an `endS` and a `worst` value.
4. Fix the problem, then add the case to the scenes of `filmAudit.test.ts`.
5. Run the whole battery: `npx vitest run src/flyover/filmAudit.test.ts`.

Limits: the frames next to a change of shot or stop are not read. The audit reads the terrain heights it is given, not what the engine had loaded. A jump seen only while tiles load is a level-of-detail question.

**Export speed.** In the measured 1080p exports, rendering and the graphics card took a quarter of the time and the encoder 4 to 5 %: most of it went to fetching tiles at each server's pace. Ask for fewer tiles and queue them better; never work around a server's limit. Compare network and main-thread times only, from a cold cache, and count cache hits from outside the page. The problems found and what was changed: [docs/benchmark.md](Benchmark#export-speed-what-the-measurements-found).

<a id="issue-to-pr"></a>
### From an issue to a pull request

**The words.**

- An *issue* is a numbered note on GitHub that describes a bug or a wish (« #42 »).
- A *branch* is your own line of commits, separate from `master` until it is merged.
- A [*pull request*](#gl-pr) (PR) asks to merge that branch into `master`. GitHub shows the changes and runs the automatic checks ([CI](#ci)) on them.

1. **Check that the change belongs.** It serves one of the promises of [`VISION.md`](Vision); otherwise it does not belong in the project.
2. **Start from an up-to-date master, on a new branch.** `git switch master`, `git pull`, then `git switch -c fix/188-short-name` (`feat/…` for a feature, `docs/…` for documentation).

   **You should see** `Switched to a new branch 'fix/188-short-name'`.
3. **Reproduce, and write down what you see** before reading code: the exact steps, a screenshot, the style or preset used. Play the film twice: a problem seen only on the first playback comes from tiles still loading ([level of detail](#d-terrain)); one that stays is in the logic.
4. **Find the chain** from what you see to the function behind it: a French label on screen, its key in `src/i18n/fr/` (search the text), the component in `src/ui/` that uses the key, the setting in `src/state/store.ts`, the module that computes ([Where do I find …](#where-index)). Components only wire things together; the decision is almost always in a [pure function](#gl-pure) of a `.ts` file.
5. **Find its tests** ([not always under the module's name](#unit-tests)) and run them alone: `npx vitest run path/to/file.test.ts`. They tell you what the function promises today.

   **You should see** them pass: the bug is a case the tests do not cover yet.
6. **Measure before changing**: a throwaway test file that calls the function with your case and prints the values (`console.log`, `console.table`; add `--silent=false` if nothing shows), or a temporary log in the running app. Do not commit it. The numbers choose your thresholds and prove the fix afterwards.
7. **Write the failing test, then the change**, within the repository's rules: no state between frames, a new `Track` field is optional and handled by both halves of `project/document.ts`, a new setting follows [the recipe](#recipe-setting).

   **You should see** the new test fail first (a `FAIL` block with `- Expected` / `+ Received`: [how to read it](#unit-tests)), then pass after your change.
8. **Check every consumer**: search the function and the pattern it relies on (for heights, `?? at.ele`); `npm run typecheck` lists every `Record` table and language file that misses a new id.
9. **Close the loop**: `npx vitest run`, `npm run typecheck`, `npm run lint`, the steps you reproduced, the [phone checks](#manual-checks) when the interface, the 3D view or the export changed, then the docs (`CHANGELOG.md` under `## Unreleased` if users can see the change, `ARCHITECTURE.md` if a contract or a documented value changes). If an issue comment pointed to the wrong place, say so in the issue.

   **You should see** all tests pass, no type error, no lint line marked `error`, and the problem gone in the app.
10. **Commit, push, open the pull request.** `git status` (check that only your files changed), `git add` with those files, `git commit -m "fix(scene): fix #42, what changes for the user"` (the prefixes are in [The commands](#commands)), `git push -u origin fix/188-short-name`, then open the pull request on GitHub (or `gh pr create`). Writing `Fixes #42` in its description closes the issue when it is merged.

    **You should see** the CI checks start on the pull request (`lint`, `test`, `webkit`, `build`, `types-os`, and `rust` when `src-tauri/` changed) and turn green. Then merge it; the website updates on its own.

<a id="pitfalls"></a>
### Common pitfalls

<table class="wide"><thead><tr><th>Pitfall</th><th>The rule and the reason</th></tr></thead><tbody><tr><td>Resources created in a React render</td><td>StrictMode runs effects twice in development. Create GPU resources (the terrain engine) in an effect and dispose them in its cleanup, never in <code>useMemo</code> (<code>TerrainLayer.tsx</code> header).</td></tr><tr><td>Float32 on the GPU</td><td>World coordinates lose precision far from the origin. Convert in JS doubles and render in a local frame near the origin (<code>geo/ellipsoid.ts</code>).</td></tr><tr><td>State between frames</td><td>Anything that remembers the previous frame makes the export differ from the preview. Camera, overlay, clouds, water, weather: functions of (progress, film time) only.</td></tr><tr><td>Things that move with time but are held</td><td>The export reuses the previous image for held frames; a new time-driven effect must be declared « timed » in <code>runExport</code> or it will freeze during stops.</td></tr><tr><td>White or flipping tiles</td><td>IGN answers a plain white tile (HTTP 200) outside France from zoom 13: the engine replaces it with the coarser tile. On phones, detail levels change in steps of ×1.1 under a tile cap; larger steps redraw a third of the view.</td></tr><tr><td>Transient 4xx</td><td>400 and 429 are retried, not taken as « no data » (<code>fetch.ts</code>): IGN sends bursts of « Layer … unknown » as 400 for valid tiles.</td></tr><tr><td>Memory that is not on the GPU</td><td>Keep per tile only what its mesh reads (<code>meshVertexGrid</code>), bound the textures (<code>textureBudgetBytes</code>), and test exports of « situation » views on a heavy project, to the end. Typed-array backing stores live outside V8's objects (a 1 MB elevation tile each) and the heap figure misses them: measure with the DevTools protocol (<code>Runtime.getHeapUsage</code> gives <code>backingStorageSize</code>).</td></tr><tr><td>An await that never ends</td><td>Every wait of the export that is not a tile goes through <code>within</code> (<code>export/capture.ts</code>, limits in <code>STEP_LIMIT_MS</code>), and a lost WebGL context is watched (<code>watchContextLoss</code>) so the frame is rendered again once the card is back. A hardware encoder whose graphics card is reset never fires <code>dequeue</code> again, and mediabunny would wait for it with « Annuler » doing nothing.</td></tr><tr><td>A 404 the browser cannot read</td><td>Check what a source sends with an <code>Origin</code> header (<code>curl -H "Origin: https://example.org" -D -</code>). Esri's Wayback archive answers its missing tiles (the sea, from zoom 14) with a 404 without <code>Access-Control-Allow-Origin</code>, which the page sees only as « Failed to fetch »: a dated source does not retry network errors and draws the latest photos instead.</td></tr><tr><td>Overpass</td><td><code>around:</code> on a polyline times out on the public server; use bounding boxes. The server answers the CORS preflight with 406: send a form-encoded POST (<code>osm/overpass.ts</code>).</td></tr><tr><td>API quotas</td><td>Open-Meteo counts a heavy request as several calls (14 variables, several places, several days) and answers HTTP 429 with the quota used up. Keep one request per track, cache it, fetch the stages of « À la suite » one at a time, and show the user which quota it is and when to retry (<code>weather/openMeteo.ts</code>).</td></tr><tr><td>iPhone tab killed</td><td>iOS gives no per-tab WebGL budget and reloads a page with too many textures (WebKit bug 300782): conservative mobile limits in <code>deviceBudget.ts</code>; imagery canvases are released once uploaded.</td></tr><tr><td>Storage can fail</td><td><code>localStorage</code> may throw (private window, quota). Use <code>getPlatform().storage</code>, which never throws; Cache Storage is absent on a non-HTTPS page (<code>tileCache</code> and <code>projectLibrary</code> are then <code>null</code>).</td></tr><tr><td>The file picker needs the click</td><td>On the website the picker must be opened synchronously from the user's click: <code>createWritableFile</code> is called before any <code>await</code> in the export start (<code>chooseVideoDestination</code>).</td></tr><tr><td>Desktop CSP</td><td>A new host added to the code but not to <code>tauri.conf.json</code> works on the website and fails in the app.</td></tr><tr><td>Service worker caches</td><td>It must never delete the caches of the app itself (offline packs, projects): only its own shell and sky caches (<code>serviceWorker.js</code> header).</td></tr><tr><td>Space bar and focus</td><td>Space must play / pause even after a click on a button or the ruler; only a keyboard-focused control keeps it.</td></tr><tr><td>GPX times</td><td>A time without a zone is UTC.</td></tr><tr><td>Library imports</td><td>Screens import primitives, never <code>@heroui/react</code>; types are <code>import type</code>; no <code>enum</code>.</td></tr><tr><td>Tailwind collisions</td><td>Do not put a plain utility next to an <code>@utility</code> that sets the same property (the winner is undefined). In an arbitrary variant <code>_</code> means a space: write selectors with hyphens, never <code>__</code> (<code>docs/architecture/interface.md</code>, « Styling »).</td></tr><tr><td>Tests tied to styling</td><td>Select by role, label or <code>data-testid</code>, never by a Tailwind or HeroUI class name.</td></tr><tr><td>A camera jolt that only shows on a real project</td><td>Steep relief makes a camera jump that is calm on a test track. Replay the film with the camera audit (<a href="#debug">Debugging</a>) instead of judging by eye, and keep every fixed case in <code>filmAudit.test.ts</code>.</td></tr><tr><td>In the project, or on the device</td><td>The blocks of the film and the settings are in the project and undone with Ctrl+Z. The work area, the folded and locked lanes, the timecode in frames and the magnet choices are not: they are lost on reload (work area) or kept per device (<code>openflyover.lanes.v1</code>, the preferences) and are no undo step. Decide first where a new timeline choice belongs.</td></tr><tr><td>An output that is not a video</td><td>The PNG image sequence has no soundtrack and no extra seconds held at the start and the end: <code>ExportController</code> skips the sound mix when <code>request.sequence</code> is set and the panel sets both holds to 0. Keep that in mind when you change either, and give any new kind of output the same <code>VideoEncodeSession</code> shape rather than a branch in <code>runExport</code>.</td></tr><tr><td>Documentation drift</td><td>Counts and lists in prose (tests, scenarios, presets, commands) go stale quickly. Prefer a pointer to the source of truth.</td></tr></tbody></table>

**Where to look**

- Configuration: `vite.config.ts`, `.github/workflows/*.yml`, `e2e/run.mjs` (its header documents the options), `scripts/`.
- Release inputs: `docs/installers.md`, `CHANGELOG.md`, `src-tauri/tauri.conf.json`.
- Manual verification: the section « Manual checks on a real machine » above.

**How to modify**

- A new npm script goes in `package.json`; document it in the table above.
- A new CI check: add a job to `ci.yml` with the same `setup-node` and `npm ci` steps.
- A new Node version: change `node-version` in every workflow of `.github/workflows/`, `engines` in `package.json` and the requirements line of the README, then test on a clean clone.

<a id="recipes"></a>
## Recipes

A recipe lists the files to touch for one common change, in order, with the real names, then what to verify. Start with [Add a setting, end to end](#recipe-setting): the others assume you have done it once. Unknown words are in the [glossary](#gl-recipes).

Every recipe ends with the same gate, typed in a terminal opened in the repository folder:

1. `npm run typecheck`: the compiler checks names and types.
2. `npm run lint`: a checker of risky code patterns.
3. `npx vitest run --maxWorkers=1`: all unit tests.
4. `npm run build`, when you touched configuration.
5. The [phone checks](#manual-checks), when you touched the interface, the 3D view or the export.

Keep the change small. Note possible extensions separately.

#### Settings and UI

- [Add a setting end to end](#recipe-setting)
- [Add a keyframed setting](#recipe-key)
- [Add a rail panel or tab](#recipe-tab)
- [Add a UI primitive](#recipe-primitive)
- [Change the palette or the spacing scale](#recipe-palette)

#### Text

- [Add a translation key or a language](#recipe-i18n)

#### Film and export

- [Add a film widget](#recipe-widget)
- [Add an export format](#recipe-export)
- [Add a data source](#recipe-source)

#### Quality and delivery

- [Add an e2e scenario](#recipe-e2e)
- [Upgrade a dependency](#recipe-upgrade)

To bump the version and release, follow the [release procedure](#release) in section 07.

<a id="recipe-setting"></a>
### Add a setting, end to end

The recipe you will use most. It walks through a real setting, line by line, with the command to run after each step and what you should see. Plan about an hour the first time.

#### What a « setting » is in this app

A [setting](#gl-setting) is one value of the project that the user chooses in a panel: a checkbox, a slider, a list. Think of the project as a saved form: each setting is one field of that form. Every setting has a name in the code (`cloudShadows`), a type (here `true` or `false`), and a [default value](#gl-default), the value a new project starts with.

All the settings live in one object, `Settings`, kept in the [store](#gl-store).

- Panels read it and change it.
- The 3D view and the film read it to draw.
- « Enregistrer » writes the whole object into the project file. Opening a file reads it back and checks every value.

All of this works over the whole object. A new setting is saved, undone (Ctrl+Z) and checked with no code of its own.

#### The journey of one value, and the places you touch

One value goes through six places:

<table class="wide"><thead><tr><th>#</th><th>File</th><th>What you change there</th><th>Why this place exists, in one sentence</th></tr></thead><tbody><tr><td>1</td><td><code>src/state/store.ts</code></td><td>Two lines: the name and type in <code>interface Settings</code>, the starting value in <code>DEFAULT_SETTINGS</code>.</td><td>It is the list of every field of the form, with the value of a blank form.</td></tr><tr><td>2</td><td><code>src/project/document.ts</code></td><td>Usually nothing. One line in <code>SETTING_CHECKS</code> if a value of the right type can still be wrong (a number out of range, an unknown name).</td><td>It writes the project file and checks each value when a file is opened, so a damaged or older file never breaks the app.</td></tr><tr><td>3</td><td><code>src/i18n/fr/&lt;domain&gt;.ts</code> and the same file in <code>en</code>, <code>es</code>, <code>it</code>, <code>de</code></td><td>One line per language: the label of the control.</td><td>The screen never contains a sentence directly: it asks for a text by its name, and gets it in the user's language.</td></tr><tr><td>4</td><td>the panel of the right tab, here <code>src/ui/SettingsPanel.tsx</code></td><td>Read the value, add its name to the section's list, add the control.</td><td>It is the screen the user touches; it changes the value in the store and nothing else.</td></tr><tr><td>5</td><td>the code that acts, here <code>src/scene/AtmosphereLayer.tsx</code></td><td>Read the value where the effect is computed.</td><td>It is where the value finally changes the picture (or the film, or the export).</td></tr><tr><td>6</td><td><code>src/state/store.test.ts</code>, <code>src/scene/TerrainLayer.test.tsx</code>, optionally <code>src/project/document.test.ts</code></td><td>Add the new line to the two full lists of settings; optionally a save-and-reopen test.</td><td>Two tests spell out every setting on purpose, so that nobody adds one by accident.</td></tr></tbody></table>

Optional extras, after the six: the setting's family of [presets](#gl-preset) (`src/project/presets.ts`), and the docs (`CHANGELOG.md`).

**Before you start**

- A terminal opened in the repository folder (the one that holds `package.json`), with Node 24 active ([Install the prerequisites](#install)). Every command below is typed there.
- A branch of your own: `git switch -c feat/my-setting`. Throw it away afterwards if you only practise.
- A second terminal with `npm run dev` running, and `http://127.0.0.1:5173` open in Chrome or Edge with the sample loaded (« Essayer avec l'exemple »). Saved files reload in the page by themselves.
- To read the code snippets: `Settings`, `useAppStore` and the like are names defined in the code; `(s) => s.settings.cloudShadows` is a small function written inline (« given the store `s`, give back its `settings.cloudShadows` »). The [React](#react) and [store](#state) parts of the mental model explain both in more depth.

#### Worked example: « Ombres des nuages » (`cloudShadows`)

The checkbox « Ombres des nuages » is in the « Lumière » tab, section « Atmosphère » (mode « Expert »). It turns the shadows of the clouds on the ground on or off. Below are the lines that make it work, in the order you would write them. To practise, repeat the steps with a name of your own (say `demoFlag`).

In the code blocks, the coloured comments (`// like this`) are this handbook's explanations, not part of the file: do not copy them. A line with `...` stands for code left out.

1. **Declare the setting and give it a default** in `src/state/store.ts`. Add the name, its [type](#gl-type) and a one-line comment to `interface Settings`, then the starting value to `DEFAULT_SETTINGS`. Put the line next to its neighbours in the panel, so the file reads in the same order as the screen.

   *src/state/store.ts*

   ```
   export interface Settings {
     ...
     /** cast shadows of the clouds on the terrain (atmosphere and weather or manual clouds only) */
     cloudShadows: boolean   // the field: its name, then its type (true or false)
     ...
   }

   export const DEFAULT_SETTINGS: Settings = {
     ...
     cloudShadows: true,     // a new project starts with cloud shadows on
     ...
   }
   ```

   Two tests keep a complete copy of the list of settings, so that a setting is never added by mistake. Add the same default there.

   *src/state/store.test.ts, test « setSetting updates one key and keeps the others », inside the expected object*

   ```
         cloudShadows: true,
   ```

   *src/scene/TerrainLayer.test.tsx, block « engine options from settings », inside const settings = { … }*

   ```
       cloudShadows: true,
   ```

   **Run** `npm run typecheck`, then `npx vitest run src/state/store.test.ts src/scene/TerrainLayer.test.tsx`.

   **You should see** the type check print its two header lines (`> tsc --noEmit -p tsconfig.app.json`) and nothing else, and the tests end with `Test Files 2 passed (2)`. Nothing has changed on screen yet.
2. **Saving and checking: usually nothing to write.** When a project is opened, `src/project/document.ts` compares each value with the default. A value of the same kind is accepted (here a `true`/`false`). Otherwise the default is used and the user gets a warning. A project saved before your setting existed gets the default. For `cloudShadows` this file needs no line.

   Add a line to `SETTING_CHECKS` only when a value of the right kind can still be wrong. The real entry for the exposure, a number that must stay between −4 and +4:

   *src/project/document.ts (SETTING\_CHECKS, one real entry)*

   ```
     exposureEv: (v) => v >= -4 && v <= 4,   // accepted only when this answers true
   ```

   This is [validation](#gl-validation). Its cousin, the upgrade (`SETTING_UPGRADES`), is only needed when you add fields to an existing group of values; see [upgrade and migration](#gl-migration).
3. **Write the label in the five languages.** Pick the [domain](#gl-i18n-key) of the tab (the file named after the area: the « Lumière » tab uses `light.ts`) and add one line, French first.

   *src/i18n/fr/light.ts, then src/i18n/en/light.ts, es/light.ts, it/light.ts, de/light.ts*

   ```
     'atmosphere.cloudShadows': 'Ombres des nuages',      // fr: the reference language
     'atmosphere.cloudShadows': 'Cloud shadows',          // en
     'atmosphere.cloudShadows': 'Sombras de las nubes',   // es
     'atmosphere.cloudShadows': 'Ombre delle nuvole',     // it
     'atmosphere.cloudShadows': 'Wolkenschatten',         // de
   ```

   The code will ask for this text as `'light.atmosphere.cloudShadows'`: the domain, a dot, then the key.

   **Run** `npm run typecheck` after the French line alone: you should see one error per other language, `src/i18n/en/light.ts(3,7): error TS2741: Property ''atmosphere.cloudShadows'' is missing in type …`. That is the compiler listing the translations still to write. Add them, run it again, then `npx vitest run src/i18n`.

   **You should see** no type error, and the i18n tests pass (they check that every language has the same keys and the same `{placeholders}`).
4. **Show the control in the panel.** Find the panel of the tab in the table of [Add a rail panel or tab](#recipe-tab) (« Lumière » is `LightSettings` in `src/ui/SettingsPanel.tsx`). Three things to add, each copied from the line next to it:

   *src/ui/SettingsPanel.tsx (LightSettings)*

   ```
   export function LightSettings() {
     // t('…') gives a text in the current language
     const t = useT()
     const atmosphere = useAppStore((s) => s.settings.atmosphere)
     ...
     // read the value; this panel redraws when it changes
     const cloudShadows = useAppStore((s) => s.settings.cloudShadows)
     ...
     // the one function that changes a setting
     const setSetting = useAppStore((s) => s.setSetting)
     ...
     return (
       <>
         // keys: the settings this section owns, for the ↺ « modifié » button
         <PanelSection title={t('light.atmosphere.title')} ... keys={['atmosphere', 'shadows', 'cloudShadows', 'nightLightEv']} min="expert">
           ...
           // shown only while « Atmosphère » is on
           {atmosphere && (
             // a ticked box shows the value; a click writes the new value; the label comes from step 3
             <Checkbox id={`${id}-cloud-shadows`} checked={cloudShadows} disabled={noCloudVolume || waitingWeather} onChange={(on) => setSetting('cloudShadows', on)}>{t('light.atmosphere.cloudShadows')}</Checkbox>
           )}
   ```

   In words: `useAppStore(...)` is a [hook](#gl-hook) that reads one value from the [store](#gl-store) through a [selector](#gl-selector); `<Checkbox … />` is a [component](#gl-component) from `src/ui/primitives/`, and `checked`, `onChange` are its [props](#gl-props); `setSetting('cloudShadows', on)` is the [action](#gl-action) that stores the new value (and makes one undo step). For a number, use `RangeField` inside a `SettingRow` instead, as the night light below it does ([excerpt in the mental model](#react)).

   **Run** `npm run typecheck`, then look at the app.

   **You should see**, in « Lumière » › « Atmosphère » (mode « Expert »), the box « Ombres des nuages », ticked. Untick it: the section head shows the [« modifié »](#gl-modified) ↺ button; Ctrl+Z ticks it again and the button goes away. Switch the language to English (top bar): the label reads « Cloud shadows ».
5. **Make it act.** Read the value where the effect is computed. Here, the 3D layer that draws the sky and the light reads the whole store once per drawn image (inside `useFrame`, the function run for every image) and sets the strength of the cloud shadows to 0 when the box is off:

   *src/scene/AtmosphereLayer.tsx (excerpt)*

   ```
     // runs each time the 3D view draws an image
     useFrame(() => {
       ...
       // read the store as it is now
       const { playback, settings, tracks } = useAppStore.getState()
       ...
       // box off, or no clouds: shadow strength 0
       cloudShadowRef.current.value = cloudsOn && settings.cloudShadows ? weather.shadowStrength * cloudFadeAt(camera.position.y) : 0
   ```

   - In a component of `src/scene/` or `src/ui/`: read the value from the store, as above.
   - In a [pure function](#gl-pure) (the `.ts` files of `flyover/`, `overlay/`, `film/`): never import the store. Add a parameter and let the caller pass the value.
   - The 3D view redraws by itself: `src/scene/renderOnDemand.ts` wakes it after any change of the settings.
   - The export reads the same store when it starts.

   **You should see** the effect in the app. For this setting: « Météo » › « Nuages », choose « Manuel » so that there are clouds, then tick and untick « Ombres des nuages »: the dark patches on the ground appear and disappear, also while the film is paused.
6. **Test it, then run the whole gate.** For a plain on/off setting, the generic tests cover saving and checking (« handles any key of DEFAULT\_SETTINGS, including keys added later » in `src/project/document.test.ts`). If your value has rules of its own (a `SETTING_CHECKS` line, a computation), add a test.

   A save-and-reopen test for `cloudShadows` would read like this. It is not in the repository. It passes inside the `describe('serializeProject / parseProject', …)` block:

   *src/project/document.test.ts (an example you could add)*

   ```
     it('keeps « Ombres des nuages » off after save and reopen, and rejects a value that is not true or false', () => {
       // a project with the box unticked
       const state = { ...STATE, settings: { ...SETTINGS, cloudShadows: false } }
       // write the file, read it back: still unticked
       expect(parseProject(serializeProject(state, 'x')).settings.cloudShadows).toBe(false)
       // a damaged value is refused and reported
       expect(sanitizeSettings({ cloudShadows: 'oui' }).invalid).toEqual(['cloudShadows'])
     })
   ```

   **Run** `npx vitest run src/project/document.test.ts`, then the gate: `npm run typecheck`, `npm run lint`, `npx vitest run --maxWorkers=1`.

   **You should see** every test file pass (`Test Files … passed`, no `FAIL`; a hint about « Transform … » printed after it is harmless), no type error, and no line marked `error` from the lint (a few existing `warning … only-export-components` lines are normal).
7. **Optional extras.** Presets: `cloudShadows` belongs to the « Carte et ambiance » family, so it is listed in `carte` of `PRESET_SCOPE_KEYS` (`src/project/presets.ts`); add yours to the family it belongs to, or to none (the « Tous les réglages » presets keep every setting anyway). If the setting lengthens the export, see « Export cost » in the checklist below. Then a line in `CHANGELOG.md` under `## Unreleased` if users can see the change.

   **Finish** with a commit and a pull request: [From an issue to a pull request](#issue-to-pr), last step.

**If it goes wrong**

**`error TS2741: Property ''atmosphere.cloudShadows'' is missing in type …` in `src/i18n/en/light.ts` (or `es`, `it`, `de`)**

A language lacks the text. Add the same key, translated, to that file. The two quotes around the name are normal.

**`error TS2741: Property 'cloudShadows' is missing in type … but required in type 'Settings'` in `src/state/store.ts`, or `error TS2345` with the same « is missing » in `src/scene/TerrainLayer.test.tsx`**

The name is in `interface Settings` but not in `DEFAULT_SETTINGS`, or not in the test's full list of settings. Add the default line there (step 1).

**The test « setSetting updates one key and keeps the others » fails, and its diff shows `+ "cloudShadows": true,`**

Not a bug: `src/state/store.test.ts` spells out every setting and yours is not in its expected list yet. The `+` line is what the code has and the test does not expect: add `cloudShadows: true,` to the expected object.

**`Property 'cloudShadow' does not exist on type 'Settings'. Did you mean 'cloudShadows'?`, or `Argument of type '"light.atmosphere.cloudShadow"' is not assignable to parameter of type 'MessageKey'`**

A typo in a setting name or a text key. The compiler checks both against the real lists; fix the spelling it points to.

**The ↺ « modifié » button does not appear when you change the value**

The name is missing from the `keys={[…]}` list of its `PanelSection`. Note that the button only shows while the value differs from the default: for `cloudShadows` (default on) it appears when you *untick* the box.

**The control changes, but the picture does not**

Check that the code of step 5 reads the same name, and the conditions of the effect (cloud shadows need « Atmosphère » on and clouds in the sky). If the picture only changes while the film plays, the value is probably kept somewhere else than `useAppStore`: `renderOnDemand.ts` only wakes the paused view for the stores it watches.

**Opening a project shows « Réglages invalides remplacés par leur valeur par défaut : … » with your setting's name**

The file holds a value of another kind than the default, or one that your `SETTING_CHECKS` line refuses. If you changed the shape of an existing setting, older files need an upgrade ([Project persistence and migration](#d-project)).

<details><summary>Checklist for later, once you have done it once</summary>

The same recipe in compact form, with the cases the worked example does not meet: objects, presets, export cost.

1. **Type and default** in `src/state/store.ts`: add the field to `interface Settings` (with a one-line comment) and to `DEFAULT_SETTINGS`; add it to the full lists of `store.test.ts` and `scene/TerrainLayer.test.tsx`. If the setting is a structured object, define its type, `DEFAULT_X`, `isValidX` and `withXDefaults` in the module that owns the concept (as `scene/lens.ts` does for `lens`) and import them into the store.
2. **Validation** in `src/project/document.ts`: nothing is needed for a boolean or a free number (the shape is checked against the default). Add an entry to `SETTING_CHECKS` when a value of the right type can still be invalid (an enum, a catalogue id, a range). If you add *fields* to an existing object setting, add or extend its entry in `SETTING_UPGRADES` so older projects and presets still load. Note that an empty array default accepts any array.
3. **Behaviour**: read it where it acts. In the 3D scene, a component under `src/scene/` selects it (`useAppStore((s) => s.settings.x)`), or reads `useAppStore.getState()` inside `useFrame`; the view wakes on its own, because `renderOnDemand.ts` reacts to any change of the app store. In a pure module, pass it as a parameter (never import the store). The export reads `useAppStore.getState().settings` at run time, so check that nothing you added is captured before the export starts.
4. **Control** in the panel of the right tab (see the table in [Add a rail panel or tab](#recipe-tab)): inside a `PanelSection title=… keys={[…, 'x']}` (the `keys` drive the « modifié » marker and the per-section reset to defaults), a `SettingRow label value paths={['x']}` for a secondary setting, or a primitive (`Switch`, `Checkbox`, `Select`, `NumberField`, `RangeField` for a slider). Write with `setSetting('x', value)`. Copy the nearest existing row.
5. **Texts**: add the label, hint and any tooltip to `src/i18n/fr/<domain>.ts` *then* to the same file of each other language, and use `t('domain.key')` from `useT()`. See [the i18n recipe](#recipe-i18n).
6. **Presets** (optional): to include it in a preset family, add the key to `PRESET_SCOPE_KEYS` in `src/project/presets.ts`.
7. **Tests**: the default and any pure logic next to the module (`store.test.ts` for the store); a round trip in `src/project/document.test.ts` (saved, loaded, an invalid value falls back to the default with a warning, a project without the key loads); a component test only if the control has logic. The i18n parity test runs by itself.
8. **Docs**: a line in `CHANGELOG.md` if visible; the user guides (`docs/user-guide.html`, `user-guide.fr.html`) if users need to know; `ARCHITECTURE.md` if it is a contract.

**Verify**

- Change it, undo (Ctrl+Z), redo: one step per drag.
- The panel shows « modifié » and the reset puts back the default.
- Save, reload, open the project: the value is back. Open an older project (or a file without the key): no error, default value.
- The export looks like the preview. Switch to English: no missing text.

No migration is needed to *add* a key: a missing key takes its default. Raise `PROJECT_VERSION` only if you change the meaning of existing data in a way `SETTING_UPGRADES` cannot express.

Changing the *default* of an existing setting needs care: a file that lacks the key would take the new look. `withLookOfItsTime` (`project/document.ts`) and `LEGACY_TRACK_GLOW` (`scene/markerSettings.ts`) hold older defaults, frozen, so a file written before opens as it looked.

</details>

<a id="recipe-key"></a>
### Add a keyframed setting

**What it is.** A keyframed setting changes along the route. The user pins values at places of the track ([keys](#gl-keyframe), one timeline row per setting). Between two keys the value glides. The exposure, the sun hour, the grading values and the opacity of the 3D labels work like this.

**Before you start.** Do the [plain setting recipe](#recipe-setting) first. Saving, undo, the timeline row and the key buttons are generic. You declare the setting in one list and read the « value at this place ». The example is the exposure (« Exposition »).

1. **Declare it as keyable** in `src/film/paramKeys.ts`: add the name to `FILM_PARAMS`, an entry to `PARAM_SPECS` (label through `t()`, `min`, `max`, `step`, `format`; `log` for a factor), to `PARAM_LANE_LABELS` and to `paramBase` (the value the setting has without a key, read from the settings). `film/model.ts` validates the keys against `FILM_PARAMS`, so nothing else changes there; the timeline lane, the undo and the project file follow.

   *src/film/paramKeys.ts (the exposure's lines)*

   ```
   export const FILM_PARAMS = ['speed', 'exposure', 'sunHour', ...] as const   // the closed list of keyable settings

     exposure: {                                          // in PARAM_SPECS: how its slider and its keys behave
       get label() {
         return t('film.param.exposure')                  // the label, in the current language
       },
       min: -4,
       max: 4,
       step: 0.1,
       format: (v) => t('film.param.exposureValue', { value: signed(v, 1) }),
     },

     get exposure() { return t('film.lane.exposure') },   // in PARAM_LANE_LABELS: the name of its timeline row

       case 'exposure':
         return settings.exposureEv                       // in paramBase: the value where no key drives it
   ```

   A `get label()` is a [getter](#gl-getter): the text is looked up each time it is read, so it follows a change of language.
2. **Read the value at the current place** where the setting acts: call the pure function `paramAt(film, base, param, atM)` instead of reading the setting itself, as the exposure and the 3D labels do (`scene/usePacing.ts` gives the hooks); keep it a function of the position along the track so the export matches the preview.

   *src/scene/AtmosphereLayer.tsx (excerpt)*

   ```
   // the keyed exposure at the marker's distance, or exposureEv when there are no keys
   gl.toneMappingExposure = sceneExposure(elevation, paramAt(film, settings.exposureEv, 'exposure', playback.progress * lengthM) + ...)
   ```
3. **Make the slider write into the key.** Wrap the setting with `useKeyedValue(param, base, setBase)` (`scene/usePacing.ts`): it shows the value at the playhead (the line of the timeline that marks the current moment) and, once the setting has keys, writes into the key there. Put `<PanelKeys target={{ kind: 'param', param }} />` under the slider for the key buttons (see `GradingPanel.tsx` and `OverlayPanel.tsx`).

   *src/ui/GradingPanel.tsx (ExposureSlider, excerpt)*

   ```
   // the value at the playhead, and a writer that knows about keys
   const [exposureEv, setExposureEv] = useKeyedValue('exposure', exposureSetting, (ev) => setSetting('exposureEv', ev))
   ...
   // the « ajouter une clé » and previous / next key buttons
   <PanelKeys target={{ kind: 'param', param: 'exposure' }} />
   ```
4. **Texts**: the label and the lane name (`film.param.*` and `film.lane.*` in `src/i18n/<lang>/film.ts` for the exposure) in every language; the key buttons already have their own messages (`keys.ts`).
5. **Tests**: `src/film/paramKeys.test.ts` (the value between keys), a round trip of a film with such a key in `src/film/model.test.ts`, and the control if it has logic.

   **Run** `npm run typecheck`, then `npx vitest run src/film/paramKeys.test.ts src/film/model.test.ts`.

   **You should see** no type error (a table typed `Record<FilmParam, …>`, which must have one entry per keyable setting, is reported here when it misses yours: add the entry it names) and both test files pass.

**Verify**

- Press the key button: a lane appears; move the slider with the playhead on the key: the key changes and one Ctrl+Z undoes it; remove the last key: the lane goes and the slider acts alone again.
- Play the film and export a short one: the value follows the keys identically.

<a id="recipe-tab"></a>
### Add a rail panel or tab

**What it is.** The *rail* is the column of icons on the side of the window (a bar at the bottom on a phone). It shows *groups* of tabs (`TAB_GROUPS` in `src/ui/shell.ts`). A switch at the top of the panel moves between the *tabs* of a group. A tab is one panel, made of foldable *sections* (`PanelSection`).

**When you need it.** Usually you need a new section in an existing tab: a few lines in one file. A new tab is rarer.

<table class="wide nowrap"><thead><tr><th>Tab id</th><th>Label</th><th>Content</th></tr></thead><tbody><tr><td><code>film</code></td><td>Mon film</td><td><code>MyFilmPanel</code>: the film tab of the express mode « Débutant », not shown in the two others</td></tr><tr><td><code>trace</code></td><td>Trace</td><td><code>TrackList</code>, <code>TrackStyleSection</code>, <code>MarkerSection</code> (<code>ui/TrackMarkerSection.tsx</code>)</td></tr><tr><td><code>carte</code></td><td>Carte</td><td><code>MapSettings</code> (<code>ui/SettingsPanel.tsx</code>), <code>LandmarkPanel</code>, <code>LabelSection</code> (<code>ui/LabelSettings.tsx</code>)</td></tr><tr><td><code>meteo</code></td><td>Météo</td><td><code>WeatherPanel</code>, <code>WeatherSettings</code></td></tr><tr><td><code>lumiere</code></td><td>Lumière</td><td><code>LightSettings</code>, <code>GradingPanel</code></td></tr><tr><td><code>survol</code></td><td>Survol</td><td><code>CameraPanel</code></td></tr><tr><td><code>objectif</code></td><td>Objectif</td><td><code>LensPanel</code> (mode « Expert »)</td></tr><tr><td><code>habillage</code></td><td>Habillage</td><td><code>OverlayPanel</code></td></tr><tr><td><code>projet</code></td><td>Projet</td><td><code>ProjectPanel</code>, offline packs (<code>OfflinePanel</code>, lazy)</td></tr><tr><td><code>reglages</code></td><td>Réglages</td><td><code>PreferencesPanel</code>: device preferences (interface mode, appearance, status bar, timeline) and the diagnostic</td></tr></tbody></table>

The shell that mounts the tabs is `src/App.tsx` (it holds `TAB_LABELS` and `GROUP_LABELS`) and its hooks in `src/ui/` (`useShell`, `useShellShortcuts`, `useStartup`, `useSessionGuards`, `useInspectSelection`, `useFileDrop`).

#### A new section in an existing tab

1. Add a `PanelSection` to the tab's panel component, with its title text and the `keys` of the settings it shows, as in the [setting recipe](#recipe-setting), step 4.
2. Optional: give it a `summary`, one line worded from the store. It shows under the title while the section is folded.
3. Add the section to `SECTIONS` in `src/ui/searchSections.ts`, so the search (<kbd>Ctrl+K</kbd>) finds it.
4. Check in the app: the section appears, folds, and shows « modifié » when one of its settings differs from its default.

#### Which interface mode shows it

The app has three modes (`Preferences.uiMode`, `UI_MODES` in `src/ui/shell.ts`): « Débutant » (the express path: « Mon film » and a playback bar), « Confirmé » and « Expert » (the two levels of the editor). A mode only hides: a hidden setting keeps its value.

- **Expert only**: `min="expert"` on the `PanelSection`. A `SettingRow` takes the same `min`. `<ModeGate min="…" paths={[…]}>` wraps any other control.
- **No `min`**: the whole editor shows it. `min="confirme"` is for the export drawer, which « Débutant » opens too.
- **A modified setting always shows**, whatever the mode. The `keys` of the section (or its `paths`) are read for that.
- **Hidden tabs** (`HIDDEN_TABS` in `src/ui/uiMode.ts`) come back while one of their settings is modified. Helpers: `useModeShows`, `useModeTabs`.
- **Search**: give the section the same `min` in `SECTIONS`. The search then shows « Disponible en mode Expert » and turns that mode on when picked.
- **Hint**: add a line to `ModeHint` (`PanelSection.tsx`) for what the panel hides, in the five languages (`shell.mode.hint.*`).

#### A link to a section of another tab

1. Make sure the target section is in `SECTIONS` (`src/ui/searchSections.ts`).
2. End the hint with `<SectionLink title="…" />` (`PanelSection.tsx`), with the key of that section's title.

The link is named after the section and opens it as the search does, through the `SectionOpener` context (`searchSections.ts`). It renders nothing outside the shell, or in « Débutant » when the section is in the editor only.

#### A new tab

1. **Give it an id** in `src/ui/shell.ts`: add it to `SHELL_TABS` (the array order is the order of the tabs) and to its group in `TAB_GROUPS`. Add it to `HOME_TABS` only if it must show on the home screen.
2. **Give it a label, an icon and its content** in the shell: an entry in `TAB_LABELS` (a [getter](#gl-getter) and an icon name) and in the `contents` of the tabs. A new group also needs an entry in `GROUP_LABELS` and a `group.<id>` name in the five languages. Every tab stays mounted: keep the fetches of a panel idempotent.
3. **An icon** in `src/ui/icons.tsx`: if no `IconName` fits, add a path to `PATHS` (icons come from Lucide, ISC licence).
4. **Its name in five languages**: key `tab.<id>` in the `shell.ts` of each language ([translation recipe](#recipe-i18n)).
5. **The panel**: a component in `src/ui/<Name>Panel.tsx`, built from `PanelSection`s.
6. **Modes**: decide which modes show the tab (`EXPRESS_TABS`, `HIDDEN_TABS` in `src/ui/uiMode.ts`).
7. **Tests**: `src/ui/shell.test.ts` (the tab lists), `e2e/run.mjs` (the `TABS` constant and the `onglets` scenario).

   **Run** `npm run typecheck` (a table typed `Record<ShellTab, …>` that misses the new id is reported here), `npx vitest run src/ui/shell.test.ts`, then `OPENFLYOVER_E2E_ONLY=accueil,onglets npm run e2e`.

   **You should see** no type error, the shell tests pass, and the e2e run print a `✓` line for each of the two scenarios.

**Verify**

- Arrow keys and Home / End move between tabs. The open tab folds on a second press.
- Phone width (390 px): the groups of the rail fit across without scrolling. A group opens the tab of it last shown.
- The shell state saved in `openflyover.shell.v1` still parses (an unknown stored tab falls back to `trace`).
- The three modes show what you intended.

<a id="recipe-i18n"></a>
### Add a translation key, or a language

**What it is.** No sentence is written inside the screens. A screen asks for a text by its name, the [translation key](#gl-i18n-key), and gets it in the user's language. The texts live in `src/i18n/<language>/<domain>.ts`, one file per area of the app. Background: [Internationalisation](#d-i18n).

**When you need it.** Every time you add or change a text the user reads, including texts drawn into the film. The French files define the keys. The compiler then lists what is left to translate.

#### A key

1. **Choose the domain**: the file of the area (`src/i18n/fr/*.ts`: the « Lumière » tab uses `light.ts`, the top bar `topbar.ts`). Keys are grouped by a prefix (`'atmosphere.…'`): follow the neighbours.
2. **Add the French text** to `src/i18n/fr/<domain>.ts`, then **run** `npm run typecheck`.

   **You should see** one error per other language, such as `src/i18n/en/light.ts(3,7): error TS2741: Property ''atmosphere.cloudShadows'' is missing in type …`.
3. **Add the same key, translated,** to the same file of `en`, `es`, `it` and `de`.
4. **Use it.** In a component: `const t = useT()`, then `t('domain.key')`. With a value: `t('domain.key', { name })` and `{name}` in the text. Outside a component (overlay, export, errors): import `t` and call it the same way.

   **Run** `npm run typecheck` and `npx vitest run src/i18n`.

   **You should see** no type error (a misspelt key is reported as `not assignable to parameter of type 'MessageKey'`) and the i18n tests pass.

**Rules.**

- No sentence built by joining pieces: write the whole sentence with `{placeholders}`.
- Plurals as `{ one, other }` with `{count}`.
- Numbers and dates through `i18n/format.ts`.
- A table of labels at the top level of a module uses [getters](#gl-getter).
- Tests run in French: a test that checks a text checks the French one.
- A new domain is a new file in every language folder and an entry in each `index.ts`.

#### A language

Rare and long: about 2,500 messages to translate.

1. Copy `src/i18n/fr/` to `src/i18n/<code>/` and translate every file, `news.ts` included. Each is typed `Messages['domain']`: the compiler lists what is left. Add the file of the resume offer in `src/i18n/resume/`.
2. Register it: add it to `loaders` in `src/i18n/index.ts` and to `LANGUAGES` in `src/i18n/languages.ts` (`code`, native `name`, BCP 47 `locale`).
3. Draw its flag in `src/ui/Flag.tsx` (SVG, one branch per code: Windows does not draw flag emoji).
4. Add its catalog to the `catalogs` map of `src/i18n/i18n.test.ts`.
5. The user guide stays in English and French: `guideUrl` (`src/ui/AppMenu.tsx`) opens the English one for the new language. The manifest and the service worker are not translated.
6. Run the i18n tests. Look at the app in the new language: long labels on a phone, and the texts drawn into the film (counters, cards, weather words, credits).

<a id="recipe-primitive"></a>
### Add a UI primitive (wrap a HeroUI component)

**What it is.** A [primitive](#gl-primitive) is the project's version of a control from the HeroUI library, wrapped once in `src/ui/primitives/`. Screens never depend on the library. Background: [The UI layer](#ui-layer).

**When you need it.** Only when no existing primitive fits a new kind of control.

1. `src/ui/primitives/<Name>.tsx`: import the component from its own entry (`import { Switch as HeroSwitch } from '@heroui/react/switch'`, never from the package root). Expose the project's props (`checked`, `onChange`, `disabled`, as in `Switch.tsx`). Add a short comment saying when to use it. Use the `Titled` wrapper for a `title` tooltip.
2. Export it and its props type from `src/ui/primitives/index.ts`.
3. Styles: if HeroUI ships a stylesheet for it, import `@heroui/styles/components/<name>.css` in `src/ui/theme.css` with `layer(components)`. Then import your skin `./primitives/<name>.css`, written with the project's tokens inside `@layer components`. Some primitives (`Tabs`, `Disclosure`, `NumberField`, `TextField`) take no HeroUI CSS: look at the closest one.
4. Use it from screens as `import { Name } from './primitives'`.
5. If it opens an overlay (menu, popover, dialog), keep the Escape order: put `data-local-escape` on the element (the shell checks it in `handlesOwnEscape`).
6. Test in `src/ui/primitives/<Name>.test.tsx`: jsdom, React's `createRoot` and `act`, as in `Tip.test.tsx`. The project has no testing-library.

**Verify**

- Keyboard use (Tab, arrows, Enter, Space, Escape) and a screen-reader label.
- Light and dark themes, 44 px touch targets on a phone.
- No HeroUI default colour visible. Contrast at least 4.5:1.

<a id="recipe-palette"></a>
### Change the colour palette or the spacing scale

**What it is.** Colours, spacings, text sizes and radii are named values ([tokens](#gl-token)) written once in `src/ui/theme.css`. Screens use the names through [Tailwind classes](#gl-tailwind).

**When you need it.** To change the look of the whole app. Change the token, not the components. The film overlay and the 3D labels have their own colours.

1. **Palette**: edit the `--color-*` tokens in the `@theme static` block of `src/ui/theme.css`. Roles (`--surface-panel`, `--text-1`, `--line`, `--accent`) map to them in `:root`. The dark theme remaps the roles in `:root[data-theme='dark']`. Recompute the contrast figures given in the comments of the dark block.
2. **Places that repeat palette values**:

   - `src/ui/appearance.ts` (`DEFAULT_APPEARANCE`, `ACCENT_PRESETS`, `CHROME_PRESETS`) and its test;
   - `index.html` (`theme-color`), `public/manifest.webmanifest` (`theme_color`, `background_color`);
   - `scripts/installer-assets.mjs`, then `npm run installer-assets`;
   - the standalone pages `docs/*.html`, this one included: each carries its own copy of the tokens;
   - the « Atelier » section of `docs/architecture/interface.md` and `docs/charter.md`.

   Search the old hex values across the repository to find the rest. The overlay palette in `src/overlay/themes.ts` is independent on purpose.
3. **Spacing**: Tailwind's unit is `--spacing` (4 px). Prefer utilities (`gap-2`, `p-3`). Hand-written CSS uses `--space-1…6` in `theme.css`.
4. **Type, control heights, radii**: `--text-caption/hint/body/title`, `--control-h`, `--control-h-lg`, `--radius-sm/md` in the same file. Do not hard-code sizes in components.

**Verify**

- Light, dark and « système » themes. Accent presets keep white text at 4.5:1 or more.
- Screenshots at 1280 px and 390 px, before and after.
- The 3D labels and the overlay are unchanged, unless you meant to change them.

<a id="recipe-widget"></a>
### Add a film widget (an element of the overlay)

**What it is.** A widget is one element drawn over the 3D image in the film and the preview: the title, the counters, the profile, the mini-map, the credits. One function draws them all on a 2D canvas ([Canvas 2D](#canvas2d)), from the position along the track.

**When you need it.** To show a new piece of information in the film. The settings of the widgets live inside the `overlay` setting, so this recipe replaces the [setting recipe](#recipe-setting) for them. Take `minimap` as the model.

1. `src/overlay/settings.ts`: define `FooSettings` (extend `Sized` for anchor and size); add `foo: FooSettings` to `OverlaySettings` and a default to `DEFAULT_OVERLAY`; add `'foo'` to `OVERLAY_ADDED_KEYS` (so older projects and presets get the default), to `PLACED_WIDGETS` (anchor and free offset) and to `STYLED_WIDGETS` (per-widget colours and fonts) as appropriate, and validate it in `isValidOverlay` (`validSized(o.foo)`).
2. `src/overlay/data.ts`: if it needs per-track values, compute them once in `prepareOverlayTrack` and read them in `overlayFrameAt(data, progress)` (pure). Extend `OverlayFrame`.
3. `src/overlay/draw.ts`: write `fooWidget(p, frame, settings, opacity): Widget | null` (sizes in overlay units, `p.u`; colours from `p.theme`; no DOM, no async) and add one line in the `collect` function of `drawOverlay` next to the others: `if (settings.foo.enabled && liveO > 0) put(placed('foo', fooWidget(of('foo'), frame, settings, liveO)))` (`placed` gives it the free position and the name the layout pass uses, so it also gets the no-overlap layout of each format). Add theme colours to the style tables in `themes.ts` if it needs its own.
4. `src/overlay/structures.ts`: only if the styles with a structure of their own (Cinéma, Journal de bord, Tableau sportif) should place it in a slot (`LAID_OUT_WIDGETS`, `STYLE_LAYOUTS` in `settings.ts`).
5. `src/ui/OverlayPanel.tsx`: a block like the one of the mini-map (`setWidget('foo', { … })`, position picker, size field). Texts in the `overlay.ts` of each language (`panel.foo`, `panel.fooHint`).
6. Tests: a drawing test with a recording context in `src/overlay/*.test.ts` (see how the others do it), the validation (`isValidOverlay`, an older project without the key in `project/legacy.test.ts` style), `OverlayPanel.test.tsx` if the block has logic.

**Verify**

- It appears in the preview and in a short export at the same place and size, at 16:9, 9:16 and 1:1.
- It follows the style, the anchor grid, the free position, and survives save and reopen.
- If its content changes with time, the export loop redraws it on held frames (the `overlayKey` in `runExport`).

<a id="recipe-export"></a>
### Add an export format

**What it is.** The export turns the film into a file: a video (a frame size, an aspect ratio, a [codec and a container](#gl-3d)), a still or a poster. Most lists are declared once. The menus, the checks of older projects and the command line follow. Background: [The export pipeline](#d-export).

#### A new aspect ratio (for example 3:2)

1. `src/export/schedule.ts`: add `{ id: '3:2', get label() { return t('video.aspect.3:2') }, x: 3, y: 2 }` to `VIDEO_ASPECTS`. `VideoAspect`, `videoSize`, `isValidVideoSettings`, the selector, the stage framing, the safe zones, the batch formats and the command line (`KNOWN_FORMATS` in `cliRender.ts`) derive from this list.
2. The `video.ts` of each language: the key `aspect.3:2`. The format icon is drawn from the ratio (`AspectIcon`).
3. Tests: `src/export/schedule.test.ts` (sizes), `batch.test.ts` if formats are listed there, an overlay check at that ratio if the layout has special cases.

#### A new codec or container

1. `src/export/encoder.ts`: add a `CodecCandidate` to `CODEC_CANDIDATES` (preference order), a factor in `CODEC_BITRATE_FACTOR`, audio candidates in `AUDIO_CANDIDATES`.
2. Add an entry to `VIDEO_CODEC_CHOICES` (`schedule.ts`) and to `CODEC_NAMES`, with its i18n key.
3. The name must be one mediabunny and the browser's `VideoEncoder` know. `pickCodec` checks with `canEncodeVideo`.
4. Linux desktop: the ffmpeg arguments are in `src-tauri/src/video.rs` (`ffmpeg_args`, `is_webm`), the choice in `nativeCodecOf` (`nativeEncoder.ts`). Add a Rust test for the arguments.

#### A new poster size

1. Add one entry to `POSTER_FORMATS` (`src/poster/settings.ts`, pixel size at 300 dpi).
2. Add its `poster.format.<id>` message. The layout is computed from the size.

#### A new platform chip, or a new word for the file name

- A chip is one entry of `PLATFORM_PRESETS` (`src/export/schedule.ts`) and its `video.platform.<id>` message.
- A new word of the file name template goes in `expandNameTemplate` in the same file, with a test in `schedule.test.ts`.

#### A new kind of output (not a video file)

1. Implement the `VideoEncodeSession` contract (`addFrame`, `finish`, `codec`, `extension`) next to `encoder.ts`.
2. Choose it where `ExportController` builds the session (next to `createExportEncoder` of `nativeEncoder.ts`). The rest of `runExport` does not change.
3. Copy the PNG image sequence, `src/export/sequenceEncoder.ts`: it reports its container and codec through `SessionCodec` (plain strings).

**Verify**

- A 5-second test film at the smallest resolution plays in an ordinary player. The size matches `videoSize`.
- Old projects (without the new value) still load. The export history and the batch still list formats.
- A new output with no sound or no video file: the summary, the file name shown after the export and a cancel still make sense.
- On a phone, the resolution cap (`exportResolutionNote`, `deviceBudget`) still applies.

<a id="recipe-source"></a>
### Add a data source (tiles, weather, landmarks)

**What it is.** A data source is an outside service the app downloads from: map tiles, the weather, OpenStreetMap landmarks.

**When you need it.** To cover a country better, or to replace a service that closed. Most of the work is checking the terms and the answers of the service.

1. **Check the terms**: open data, no key, usage allowed here. Verify with a real request sent with an `Origin` header: status, `Access-Control-Allow-Origin`, tile size, maximum zoom. Write the result in `docs/sources.md`.
2. `src/terrain/sources.ts`: add a `TerrainSource` or `ImagerySource` to `TERRAIN_SOURCES` or `IMAGERY_SOURCES` (`id`, `urlTemplate` with `{z}/{x}/{y}`, zoom range, `tileSize`, attribution through `t()`, `coverage` if regional). Add its messages to the `terrain.ts` of each language.
3. **Desktop CSP**: add the host to `img-src` (tiles) and, for a data service, to `connect-src` in `src-tauri/tauri.conf.json`.
4. `vite.config.ts`: only if the host sends no CORS header, add it to `TILE_PROXIES` for development. The production site cannot proxy.
5. `src/offline/policy.ts`: add an entry to `OFFLINE_POLICIES` (mandatory: a source without one is refused offline), with its `offline.policy.*` messages.
6. **Default choice**: a national source is picked for the first track of its country when it has a country outline (`defaultImageryFor` in `sources.ts`, `geo/countryOutlines.ts`).
7. **Retirement**: to retire an id, map it to its replacement in `REMOVED_IMAGERY_SOURCES` (`src/project/document.ts`).
8. **Attribution**: the status bar and the film credits read `attribution`. Add a main source to the README « Data sources » table.

**Verify**

- Choose it in « Carte », fly a short track, export a still.
- Tiles load on the website *and* in the desktop app.
- The credit line shows. The offline policy is respected.

<a id="recipe-e2e"></a>
### Add an end-to-end scenario

**What it is.** A scenario drives the real app in a headless Chrome, as a user would: it clicks, types, waits and checks what the page shows.

**When you need it.** To protect a user path that unit tests cannot see (a menu, a dialog, a save and reopen). CI runs the suite on every pull request without the export scenario, and whole on release pull requests: run it yourself before a large interface change ([End-to-end tests](#e2e)).

1. Read the helpers at the top of `e2e/run.mjs`: `until`, `clickButton`, `switchOf`, `selectOption`, `laneCount`, `waitForScene`, `exposeStores`, `assert`.
2. Add an object to the `SCENARIOS` array: `{ id: 'my-id', title: 'French sentence', async run({ page, url, newPage }) { … } }`; optional `retries`, `skip`, `logLevel`. Scenarios run **in order in the same page**, so the state left by the previous ones (the sample loaded by `accueil`) carries over: put yours after the ones it relies on, or start it with `page.goto(url)` and a fresh `newPage()`.
3. Select by role, label or `data-testid` (`[data-testid="tab-carte"]`, `[role="group"][aria-label="Plans"]`), never by a styling class. Reach the stores through `window.__e2e` after `exposeStores(page)`.
4. A console error fails the scenario unless it matches `ALLOWED_ERRORS` (network noise). Do not widen that list to hide a real error.
5. Run alone with its prerequisites: `OPENFLYOVER_E2E_ONLY=accueil,my-id npm run e2e`. Failure screenshots go to the temporary folder printed at the end.

<a id="recipe-upgrade"></a>
### Upgrade a dependency

**What it is.** The project uses npm packages and Rust crates at exact versions written in the [lock files](#gl-web). Dependabot opens the update pull requests every week. A minor or patch update merges on its own once the checks are green. A major one, and the « rendering » group, wait for you.

**When you need it.** For a security fix, a bug fixed upstream or a feature you need. Move one package or one family at a time.

1. List what is out of date: `npm outdated`. Ranges in `package.json` are carets (`^`), except TypeScript, pinned with a tilde (`~7.0.2`). Read the release notes, especially for a major.
2. `npm install <pkg>@<version>` updates `package.json` and `package-lock.json`. Commit both.
3. Families that move together:

   - `three`, `@types/three`, `@react-three/fiber`, `drei`, `postprocessing`, `@takram/*` (check peer dependencies);
   - `@heroui/react`, `@heroui/styles`, `react-aria`, `react-aria-components`;
   - `tailwindcss` and `@tailwindcss/vite`;
   - `vitest` and `@vitest/coverage-v8`;
   - `react`, `react-dom` and their `@types`.
4. Run the full gate: type check, lint, unit tests, `npm run build` (watch the chunk sizes: warning limit 800 kB, and `check-bundle-size.mjs`), then `npm run e2e`. Look at the 3D view and a short export by eye ([manual checks](#manual-checks)).
5. **Rust and Tauri**: `@tauri-apps/api`, `@tauri-apps/cli` and the npm plugins move with the `tauri` and `tauri-plugin-*` crates of `src-tauri/Cargo.toml`. Update both sides together and read Tauri's release notes. `cargo update -p <crate>` changes `Cargo.lock`. CI runs `cargo test --locked`, which fails when the manifest and the lock disagree. `rust-version = "1.95"` is what `sysinfo` 0.40 asks for.
6. A change of what the app ships opens a release pull request by itself (`release-pr.yml`), with the licences regenerated. `mediabunny` is MPL-2.0: modifying its files obliges you to publish the modifications.

<a id="glossary"></a>
## Glossary

Web, 3D and Rust terms in the sense they have here, then the project's own vocabulary with the French words of the interface. The English interface follows [the terminology table of docs/architecture/interface.md](Architecture-interface#internationalisation).

<a id="gl-web"></a>
### Web and tooling

#### Bundler

Tool that merges many source modules into few optimised files and splits rarely used code into on-demand chunks. Here: Vite (Rolldown).

#### Chunk

One output file of the bundler, loaded on demand through `import()`.

#### DOM

The tree of elements of the page that the browser draws. React updates it for you.

#### ES module

JavaScript's native module system (`import` / `export`); the whole code base uses it.

#### HMR

Hot module replacement: the dev server swaps a changed module in the running page without a reload.

#### Lock file

`package-lock.json`, `Cargo.lock`: exact versions of every dependency, committed.

#### Lint

Static analysis for risky or inconsistent code. Here `oxlint`.

#### jsdom

A simulated browser in Node, used by tests that need a DOM.

#### Web Worker

A background thread that talks to the page by messages. Here: the tile workers (`terrain/tileWorker.ts`) and a timer for a hidden page (`export/capture.ts`).

#### Promise / async

A value that arrives later (a future); `await` pauses the function until it does, without blocking the page.

#### Service worker

A script that sits between page and network and can answer from a cache. Website only: `platform/serviceWorker.js`. Not a Web Worker.

#### Static site

A folder of files served as they are; all logic runs in the visitor's browser.

#### Cache Storage

Browser store of responses keyed by URL; here the offline tiles and « Mes projets ».

#### CORS

The browser rule that a page may read a response from another site only if that site allows it with a header. Every tile source must send it.

#### CSP

Content security policy: the list of origins a page may load from or contact. Set for the desktop app in `tauri.conf.json`.

<a id="gl-react"></a>
### React and interface

<a id="gl-component"></a>
#### Component

A piece of the screen written as a function: it receives inputs (props) and returns what to show, in an HTML-like notation. A checkbox with its label is a component; a whole panel (`LightSettings`) is one too, made of smaller ones.

<a id="gl-props"></a>
#### Props

The inputs of a component, written like HTML attributes: in `<Checkbox checked={cloudShadows} disabled={noCloudVolume || waitingWeather} onChange={…}>`, `checked` and `onChange` are props. Like the arguments of a function call.

#### State

Data that, when changed, makes the interface redraw. Local (`useState`) or shared (a store).

<a id="gl-hook"></a>
#### Hook

A function named `use…` that a component calls to get memory or a connection to the outside: `useAppStore(…)` reads the store, `useT()` gives the translation function. Call hooks at the top of the component, never inside an `if` (the lint checks it).

#### Effect

`useEffect`: code run after render, with a cleanup, to talk to the outside world.

#### JSX / TSX

HTML-like notation inside JavaScript / TypeScript; the file extension is `.tsx`.

<a id="gl-selector"></a>
#### Selector

The small function you give the store to say which value you want: `(s) => s.settings.cloudShadows` reads « given the store `s`, give back its `settings.cloudShadows` ». The component is redrawn only when that value changes.

<a id="gl-store"></a>
#### Store (zustand)

The app's shared memory: one object holding the tracks, the settings and the playback, plus the functions (actions) that change it. Panels, the 3D view and the export all read the same one, so a change made in a panel is seen everywhere. Here `useAppStore` (`src/state/store.ts`, made with the zustand library) and about thirty smaller ones.

#### Suspense / lazy

On-demand loading of a component with a placeholder while it loads.

#### StrictMode

A development mode that runs effects twice to expose leaks.

<a id="gl-primitive"></a>
#### Primitive

The project's wrapper of a HeroUI component, in `src/ui/primitives/`.

<a id="gl-token"></a>
#### Token

A named design value (colour, radius, spacing) in `theme.css`.

<a id="gl-tailwind"></a>
#### Utility class (Tailwind class)

A short class name that sets one thing of an element's look: `gap-2` (spacing), `text-hint` (text size), `rounded-sm` (corners). The look of a component is the list of such classes in its `className`. `@utility` names a repeated combination ([The UI layer](#ui-layer)).

#### React Aria

Adobe's headless components for keyboard, focus and screen-reader behaviour, under HeroUI.

<a id="gl-3d"></a>
### 3D, video and sound

#### WebGL

The browser's API to the graphics card.

#### Shader

A small program that runs on the GPU per vertex or pixel.

#### Mesh

A surface made of triangles; a terrain tile is a 65 × 65 vertex grid plus skirts.

#### Texture

An image painted on a mesh; here the composed aerial photo of a tile.

#### Scene graph

The tree of objects three.js renders.

#### Render loop

The per-frame cycle: update, draw. Here on demand (`frameloop="demand"`).

#### Post-processing

Image effects applied after the scene is drawn (haze, tone mapping, grading, bloom).

#### LOD

Level of detail: finer tiles near the camera, coarser far away. Here a quadtree.

#### DEM

Digital elevation model; here elevation tiles decoded from colours (Terrarium).

#### Tile (XYZ)

A square map image addressed by zoom z, column x, row y; y = 0 at the north.

#### Draping

Laying the track line on the ground: each point takes the terrain height under it, or its recorded elevation where no terrain is loaded, times the exaggeration, plus a 3 m lift (`computeDrapedPositions`).

#### Skirt

Edge of a tile lowered below the ground to hide cracks between detail levels.

#### ECEF / local frame

Earth-centred coordinates; the local tangent frame the scene uses (X east, Y up, Z south).

#### Geoid / MSL

Mean sea level surface; heights are above it (`geo/geoid.ts`).

#### Canvas 2D / OffscreenCanvas

A drawing bitmap with 2D commands; the overlay and the poster are drawn on one.

#### Frame / fps

One image of the film / images per second (24, 30, 60).

#### Codec / container

The compression of video or sound (H.264, VP9, AAC, Opus) / the file format that holds the streams (MP4, WebM).

#### WebCodecs

Browser API to the system's encoders. **mediabunny** writes the container.

<a id="gl-loudness"></a>
#### Loudness (LUFS)

How loud a soundtrack is heard to be, measured in LUFS (the unit of the ITU-R BS.1770 standard). Platforms play films at a similar level, so « Normaliser le volume » brings the sound to −14, −16 or −23 LUFS and keeps the peaks under −1 dB (`film/loudness.ts`).

<a id="gl-sequence"></a>
#### Image sequence

An output made of one numbered image per frame (`name_00001.png`, `name_00002.png`…) instead of a video file, for an editing application. « Séquence d'images PNG » (`export/sequenceEncoder.ts`).

#### ffmpeg

A command-line video tool; used by the Linux desktop app where WebCodecs is missing.

#### SwiftShader

Software GPU used by headless Chromium in tests: correct, slow.

<a id="gl-rust"></a>
### Rust and Tauri

#### Crate

A Rust package, library or program.

#### Cargo

Rust's build tool and package manager (`Cargo.toml`, `Cargo.lock`, `cargo test`).

#### Tauri

Framework showing a web site in a native window with a small Rust backend.

#### Web view

The operating system's own browser engine inside the window (WebView2, WebKit, WebKitGTK).

#### Command

A Rust function the page can call with `invoke` (`#[tauri::command]`).

#### Plugin

Packaged native feature: dialog, fs, oauth, opener, and for updates updater and process.

#### Capability / permission

The allow-list of what the window may call; `capabilities/default.json`.

#### IPC

Inter-process communication between the web view and the Rust process.

#### fs scope

The set of paths the page may read or write; grown by dialogs and by `cli.rs` / `opened.rs`.

<a id="gl-project"></a>
### Project vocabulary (English, with the French UI word)

#### Track

The imported recording (GPX, FIT, IGC or KML) as a `Track`. Rail group and tab « Trace ».

#### Progress

0 to 1: fraction of the track's distance where the marker is.

#### Film time

Seconds at ×1 from the very first frame, opening included. `playback.timeS`.

#### Film clock

The pure mapping from film time to phase and progress (`film/clock.ts`).

#### Flyover (« Survol »)

The camera flight along the track; the tab of the camera settings.

#### Pacing

How the stops and speed portions change the speed along the flight (`flyover/pacing.ts`).

#### Shot (« Plan »)

Opening or closing camera move: « Ouverture », « Clôture ».

#### Stop / hold (« Arrêt »)

A pause of the film at a place, with its own camera. « Arrêts automatiques » (off by default) generates stops at highlights.

#### Speed section

A section of the track flown faster or slower (`film.speeds`).

<a id="gl-keyframe"></a>
#### Keyframe (« Image clé »)

A saved camera view along the track; also parameter keys (speed, exposure, sun hour, grading, 3D labels) and marker keys.

#### Lane

A row of the timeline: « Plans », « Nuits », « Textes », « Médias », « Musique », « Marqueur », « Étapes », and one row per keyed setting. A lane can be folded and locked. The choice is kept on the device, not in the project (`ui/laneState.ts`). A block too short for its name shows it on a flag over the lane (`placeFlags` in `film/timeline.ts`).

<a id="gl-work-area"></a>
#### Work area

A stretch of the timeline marked with an in point and an out point (keys I and O). The preview loops inside it so that you can work on a few seconds; it is not saved and the export still renders the whole film (`film/workArea.ts`).

#### Filmstrip

Small frames of a video clip drawn along its block on the timeline, to find a moment without playing it. Read once per clip, never saved (`ui/Filmstrip.tsx`).

#### Ripple

An edit that moves what follows so that no gap is left: Shift+Delete on a block, or Shift held while dragging its end, shifts the later blocks of the same lane by the same amount (`rippleRemove`, `rippleDrag` in `film/timeline.ts`).

#### Day card (« Carte de jour »)

On a track recorded over several days, a card shown at the start of each day with its date, distance, climb and weather. It is drawn at every frame from the track, not stored as a text (`film/days.ts`, `dayCardAt`).

<a id="gl-high-view"></a>
#### High view (« Vue haute pendant la nuit »)

During the night pause between two days, the camera rises to look at the next day's route, then dives back to the marker at dawn (`dayViewAt`). In « À la suite », « Revoir l'étape finie » shows the stage just finished, over the night or during a pause of `RECAP_S` seconds before the cut (`recapViewAt`). Both are in `flyover/filmCamera.ts`.

#### Camera audit

A replay of a film frame by frame that measures jolts of the camera, a camera too close to the ground and a marker leaving the frame. Run from a test, not from the interface (`flyover/filmAudit.ts`; [Debugging](#debug)).

#### Overlay (« Habillage »)

Everything drawn over the 3D image; the tab of its settings. « Afficher l'habillage » (`overlay.enabled`) shows the live widgets only; the titles have their own switches and the timeline texts always show (`drawOverlay` in `overlay/draw.ts`).

#### Landmarks (« Repères »)

Summits, passes, huts, lakes and places from OpenStreetMap; « Repères et points d'intérêt » lists them with your own points of interest.

#### Lens (« Objectif »)

Motion blur, bloom, lens flare, depth of field, all off by default.

#### Poster (« Affiche »)

Printable poster of the outing (A4, A3, square, 300 dpi).

#### Year in review (« Bilan »)

One film of a season of outings: a `race.sequence` with `race.bilan`. `flyover/bilan.ts` plans it (`planBilan`: tracks grouped into regions, regions ordered by first date). `bilanInputs` (`film/junctions.ts`) gives the clock its junctions and equal stage times. `OverlayFrame.cumul` holds the counters that climb, `bilanStampAt` the date stamp.

#### Stage (« Étape »)

One track of a sequence. « À la suite »: stages flown one after the other. « En parallèle »: ghost race.

#### Common card / own setting (« Réglage commun / propre »)

In « À la suite », the transition and the stage card are set once for all stages in « Trace › Plusieurs traces » (`junctionDefault`). A transition or card changed from its block on the timeline stores only what differs (`hasOwnTransition`, `hasOwnCard`, `StoredStageCard` in `film/junctions.ts`).

#### Junction (« Transition » in the app)

The transition between two stages. Three choices: « Passage » (« Coupe », « Fondu au noir », « Fondu au blanc »), « Passer la nuit » (stages on two days) and « Revoir l'étape finie » (`junctionPlan` in `film/junctions.ts`).

#### Gabarit (« Film automatique »)

A template that sets the length, the camera, the overlay style, the cards and the export format of a film in one step: « Court », « Standard », « Long » (`film/autoFilm.ts`). « Standard » is applied to the first track of a project.

#### Express path (« Mon film »)

The mode « Débutant »: one film tab (`ui/MyFilmPanel.tsx`) and a playback bar (`ui/PlaybackBar.tsx`) in place of the editor's tabs and timeline.

#### Interface mode

« Débutant », « Confirmé » or « Expert » (`Preferences.uiMode`). A mode only hides panels and rows. The film is the same in the three (`ui/uiMode.ts`).

#### Error zone

A part of the shell wrapped in `<ErrorBoundary zone>`: a crash shows a line in its place and the rest stays usable (`ui/ErrorBoundary.tsx`).

#### Chaining (« Enchaîner »)

Merging several tracks into one route.

#### Planned outing (« Prévoir la sortie »)

Estimated times for a route without times.

#### Offline pack (« Hors ligne »)

Tiles of a corridor along the track kept for use without a connection.

<a id="gl-preset"></a>
#### Presets (« Préréglages »)

Named sets of settings the user saves and applies in one click, either all settings or one family (« Carte et ambiance », « Trace, marqueur et étiquettes »…: `PRESET_SCOPES`; the settings of each family in `PRESET_SCOPE_KEYS`, `src/project/presets.ts`).

#### My projects (« Mes projets »)

Projects kept inside the app, with thumbnails.

<a id="gl-modified"></a>
#### « Modifié »

The marker of a setting or section that differs from its default: a round ↺ button (`ModifiedMarker`) that resets it.

#### Export quality

« Standard / Haute / Maximale »: bitrate and cost of the effects at export time.

#### « Atelier »

The charter of the interface: cool blue-grey neutrals, graphite bars, one blue accent, Manrope headings, IBM Plex for the text (values in `src/ui/theme.css`, described in `docs/charter.md`).

#### D+, Col, Sommet, Refuge

Elevation gain, pass, peak or summit, mountain hut (not a UI mode).

#### Safe zones (« Zones de sécurité »)

Guides showing the margins of a social-network format; key <kbd>G</kbd>.

<a id="gl-recipes"></a>
### Words used in the recipes

<a id="gl-setting"></a>
#### Setting (« réglage »)

One value of the project chosen by the user in a panel, like one field of a saved form. All of them form the `Settings` object, saved in the project file.

**Here** `interface Settings` and `DEFAULT_SETTINGS` in `src/state/store.ts`; recipe: [Add a setting](#recipe-setting).

<a id="gl-default"></a>
#### Default value

The value a setting has in a new project, and the value used when a file lacks the setting or holds a wrong one. The ↺ button of its section puts it back.

**Here** `DEFAULT_SETTINGS` in `src/state/store.ts`.

<a id="gl-type"></a>
#### Type, interface

A type says what kind of value a name holds (`boolean`: true or false; `number`; `string`: text). An `interface` lists the fields of an object with their types, like a C struct. TypeScript checks them before the program runs, then removes them.

**Here** `interface Settings`; the checker is `npm run typecheck`.

<a id="gl-typecheck"></a>
#### Type check

The compiler reads every file and reports names and types that do not match (a typo, a missing translation, a missing field), without running anything. Errors look like `file(line,column): error TS2741: …`.

**Here** `npm run typecheck`.

<a id="gl-action"></a>
#### Action

A function of the store that changes it. The panels never edit a value directly; they call an action, which also makes the undo step.

**Here** `setSetting('cloudShadows', on)`.

<a id="gl-validation"></a>
#### Validation

Checking a value read from outside (a project file, a preset) before using it. A refused value is replaced by the default, with a warning, never a crash.

**Here** `sanitizeSettings` and `SETTING_CHECKS` in `src/project/document.ts`.

<a id="gl-migration"></a>
#### Upgrade and migration

Code that turns data saved by an older version into the current shape, so old files keep opening. An *upgrade* fills in fields added to one setting since; a *migration* converts a whole file from one format version to the next, and is rare.

**Here** `SETTING_UPGRADES`, `MIGRATIONS` and `PROJECT_VERSION` in `src/project/document.ts` ([details](#d-project)).

<a id="gl-i18n-key"></a>
#### Translation key (i18n key), domain

The name a screen uses to ask for a text: `'light.atmosphere.cloudShadows'`. The first part is the domain, the file the text lives in (`light.ts`); the rest is the key inside it. « i18n » is short for internationalisation.

**Here** `src/i18n/<language>/<domain>.ts`; used with `t('…')`.

<a id="gl-getter"></a>
#### Getter

A field written `get label() { return t('…') }`: its value is computed each time it is read instead of once. Used for labels kept in tables, so that they follow a change of language.

<a id="gl-pure"></a>
#### Pure function

A function whose result depends only on its arguments and which changes nothing else, like a maths function. Easy to test, and what makes the export identical to the preview. Pure modules never read the store; the caller passes the values.

**Here** most `.ts` files of `geo/`, `flyover/`, `film/`, `overlay/`.

<a id="gl-section"></a>
#### Section (`PanelSection`)

A foldable block of a tab with a title and controls. Its `keys` list the settings it owns: they drive the ↺ « modifié » button of its head. Its optional `summary` says what is set while it is folded.

**Here** `src/ui/PanelSection.tsx`.

<a id="gl-unit-test"></a>
#### Unit test, test file

A small program that calls one part of the code with known inputs and checks the result. Files end in `.test.ts` or `.test.tsx`, next to the code they test.

**Here** `npx vitest run <file>` runs one file ([Unit tests](#unit-tests)).

<a id="gl-pr"></a>
#### Branch, commit, pull request

A commit is one saved change; a branch is a line of commits apart from `master`; a pull request asks to merge a branch into `master`, after the automatic checks (CI) pass.

**Here** [From an issue to a pull request](#issue-to-pr).

<a id="gl-npx"></a>
#### `npm run …`, `npx …`

`npm run typecheck` runs a command named in the `scripts` of `package.json`; `npx vitest` runs a tool installed in `node_modules/` by `npm ci`. Both are typed in a terminal opened in the repository folder.

<a id="where-index"></a>
### Where do I find …

<table class="wide"><thead><tr><th>I want …</th><th>Look in</th></tr></thead><tbody><tr><td>the list of every setting, and its default</td><td><code>src/state/store.ts</code>: <code>Settings</code>, <code>DEFAULT_SETTINGS</code></td></tr><tr><td>the code behind a French label</td><td>search the text in <code>src/i18n/fr/</code> to get its key, then the key in <code>src/ui/</code></td></tr><tr><td>to change how the flyover duration or the marker speed is set (« Régler par »)</td><td><code>src/ui/FlightDurationField.tsx</code>; the conversions in <code>src/flyover/flightSpeed.ts</code></td></tr><tr><td>the tools that edit a track (trim, cut, spikes, pauses, simplify, reverse, time shift, GPX export)</td><td><code>src/import/tools/*.ts</code> (pure, tested in <code>tools.test.ts</code>); the screen <code>src/ui/TrackTools.tsx</code>; applying and exporting <code>src/ui/applyTrackTool.ts</code></td></tr><tr><td>the shared data types</td><td><code>src/core/types.ts</code></td></tr><tr><td>the « Film automatique » gabarits (« Court », « Standard », « Long »), the film made at the first import</td><td><code>src/film/autoFilm.ts</code> (<code>AUTO_FILM_TEMPLATES</code>, <code>FIRST_AUTO_FILM</code>); <code>applyAutoFilm</code> in <code>src/ui/autoFilm.ts</code>; the dialog in <code>src/ui/AutoFilmDialog.tsx</code>; <code>runImport</code> in <code>src/ui/projectActions.ts</code></td></tr><tr><td>the root of the 3D view; the per-frame placement of camera and marker</td><td><code>src/scene/FlyoverCanvas.tsx</code>; <code>src/scene/FlyoverRig.tsx</code></td></tr><tr><td>the water: the sea, lakes, rivers and streams</td><td><code>src/osm/water.ts</code> (queries, reduction), <code>src/osm/coast.ts</code> (the sea from the coastline), <code>src/scene/waterMesh.ts</code> and <code>riverStrip.ts</code> (meshes), <code>src/scene/WaterLayer.tsx</code> (draping, shader)</td></tr><tr><td>the trees of the forests: where they stand, their shape, how many</td><td><code>src/scene/forestPoints.ts</code> (placement), <code>treeGeometry.ts</code> (shapes), <code>ForestLayer.tsx</code> (drawing), <code>src/core/deviceBudget.ts</code> (<code>maxTrees</code>)</td></tr><tr><td>when the 3D view redraws</td><td><code>src/scene/renderOnDemand.ts</code></td></tr><tr><td>camera styles and presets; the camera maths</td><td><code>src/flyover/cameraSettings.ts</code>; <code>camera.ts</code>, <code>filmCamera.ts</code></td></tr><tr><td>the film model and clock</td><td><code>src/film/model.ts</code>, <code>src/film/clock.ts</code></td></tr><tr><td>the timeline screen; its pure edits</td><td><code>src/ui/Timeline.tsx</code> and <code>src/ui/timeline/</code>; <code>src/film/timeline.ts</code></td></tr><tr><td>overlay drawing, settings, styles</td><td><code>src/overlay/draw.ts</code>, <code>settings.ts</code>, <code>themes.ts</code></td></tr><tr><td>the export loop; frame schedule; encoder</td><td><code>src/export/ExportController.tsx</code> (<code>runExport</code>); <code>schedule.ts</code>; <code>encoder.ts</code></td></tr><tr><td>the export panel and its state</td><td><code>src/ui/ExportPanel.tsx</code>; <code>src/export/store.ts</code></td></tr><tr><td>to check a camera jump or a camera too close to the ground; the lift of the opening and closing shots</td><td><code>auditFilmCamera</code>, <code>replayFilm</code>, <code>auditPoses</code> in <code>src/flyover/filmAudit.ts</code>, its battery <code>filmAudit.test.ts</code> (<a href="#debug">how to run it</a>); <code>shotLift</code>, <code>liftedBlend</code> in <code>src/flyover/filmCamera.ts</code></td></tr><tr><td>the cards of the days of a long track, the night pauses, the high view</td><td><code>src/film/days.ts</code>, <code>clock.days</code> in <code>film/clock.ts</code>, <code>dayCardAt</code> in <code>overlay/data.ts</code>, <code>dayWidget</code> in <code>overlay/draw.ts</code>, <code>dayViewAt</code> in <code>flyover/filmCamera.ts</code>, the panel <code>src/ui/NightSettings.tsx</code></td></tr><tr><td>where the opening title and the closing card sit in time</td><td><code>cardWindow</code>, <code>dragCard</code> in <code>src/film/cards.ts</code>; <code>title.window</code>, <code>end.window</code> (<code>CardWindow</code>) in <code>src/overlay/settings.ts</code></td></tr><tr><td>the hours of sun of the « Accéléré » shot</td><td><code>shotSunHoursOf</code>, <code>shotSunDate</code> in <code>src/flyover/sun.ts</code>; <code>FilmShot.sunHours</code> in <code>src/film/model.ts</code></td></tr><tr><td>several blocks at once, copy and paste, ripple, the keyboard shortcuts of the timeline</td><td><code>src/film/timeline.ts</code> (<code>dragBlocks</code>, <code>copyBlocks</code>, <code>pasteBlocks</code>, <code>rippleRemove</code>), <code>src/ui/blockClipboard.ts</code>, the <code>src/ui/SeekShortcuts.tsx</code>, <code>src/ui/shortcuts.ts</code></td></tr><tr><td>the work area (in and out); foldable and lockable lanes; the filmstrip</td><td><code>src/film/workArea.ts</code>; <code>src/ui/laneState.ts</code> (<code>localStorage</code> key <code>openflyover.lanes.v1</code>); <code>src/ui/Filmstrip.tsx</code></td></tr><tr><td>export formats for platforms, the file name template, the render-time estimate</td><td><code>PLATFORM_PRESETS</code>, <code>expandNameTemplate</code> in <code>src/export/schedule.ts</code>; <code>rateFromHistory</code>, <code>estimateRenderSeconds</code> in <code>src/export/history.ts</code>; <code>src/ui/ExportPanel.tsx</code></td></tr><tr><td>the render queue; rendering with the window hidden</td><td><code>src/export/queue.ts</code> (<code>runQueue</code>, <code>runRenderQueue</code>, <code>parseQueue</code>, key <code>openflyover.renderQueue.v1</code>), <code>src/ui/RenderQueue.tsx</code>; <code>wait</code> in <code>src/export/capture.ts</code></td></tr><tr><td>« Ouvrir le dossier » and the last folder</td><td><code>Platform.revealFile</code> (<code>src/platform/platform.ts</code>, <code>desktop.ts</code>), permission <code>opener:allow-reveal-item-in-dir</code> in <code>src-tauri/capabilities/default.json</code></td></tr><tr><td>loudness normalisation</td><td><code>src/film/loudness.ts</code> (<code>measureLoudness</code>, <code>normaliseLoudness</code>, <code>limitPeaks</code>), called from <code>src/export/ExportController.tsx</code></td></tr><tr><td>AV1; the PNG image sequence</td><td><code>AV1_CANDIDATE</code>, <code>SessionCodec</code> in <code>src/export/encoder.ts</code>; <code>src/export/sequenceEncoder.ts</code>, <code>ExportRequest.sequence</code></td></tr><tr><td>to run my own copy of the website</td><td><a href="Self-hosting"><code>docs/self-hosting.md</code></a> (the whole path); <code>BASE_PATH</code> in <code>vite.config.ts</code>; <a href="Deploying"><code>docs/deploying.md</code></a> for the server details</td></tr><tr><td>tile URLs, zoom ranges, attributions</td><td><code>src/terrain/sources.ts</code>; the checks in <code>docs/sources.md</code></td></tr><tr><td>the terrain engine</td><td><code>src/terrain/engine.ts</code>, <code>quadtree.ts</code></td></tr><tr><td>weather and landmarks requests and caches</td><td><code>src/weather/openMeteo.ts</code>; <code>src/osm/overpass.ts</code></td></tr><tr><td>the project file format; migrations; undo</td><td><code>src/project/document.ts</code>, <code>file.ts</code>; <code>history.ts</code></td></tr><tr><td>keyboard shortcuts and the help dialog</td><td><code>src/ui/shortcuts.ts</code> (<code>SHORTCUTS</code>); <code>src/ui/HelpDialog.tsx</code></td></tr><tr><td>messages shown over the view (toasts)</td><td><code>src/ui/toast.ts</code> (<code>showToast</code>), <code>src/ui/Toaster.tsx</code></td></tr><tr><td>device preferences: theme, language, layout</td><td><code>src/ui/preferences.ts</code>, <code>appearance.ts</code>, <code>shell.ts</code></td></tr><tr><td>design tokens, scales, shared classes</td><td><code>src/ui/theme.css</code>, <code>utilities.css</code>, <code>appearance.css</code></td></tr><tr><td>icons; fonts</td><td><code>src/ui/icons.tsx</code>; <code>public/fonts/</code>, <code>src/ui/fonts.css</code></td></tr><tr><td>file open, save, storage, tile cache</td><td><code>src/platform/platform.ts</code> (contract), <code>web.ts</code>, <code>desktop.ts</code></td></tr><tr><td>the service worker and install prompts</td><td><code>src/platform/serviceWorker.js</code>, <code>webApp.ts</code>, <code>vite.config.ts</code></td></tr><tr><td>phone and tablet limits</td><td><code>src/core/deviceBudget.ts</code>; <a href="Architecture-desktop-mobile#device-budget-srccoredevicebudgetts">docs/architecture/desktop-mobile.md</a></td></tr><tr><td>the diagnostic report</td><td><code>src/export/diagnostic.ts</code>, <code>src/ui/DiagnosticDialog.tsx</code></td></tr><tr><td>the Rust commands; the desktop security policy</td><td><code>src-tauri/src/lib.rs</code>; <code>capabilities/default.json</code>, <code>tauri.conf.json</code></td></tr><tr><td>the sample track; the geoid grid</td><td><code>public/samples/</code> (a real hike; the synthetic test fixture is made by <code>scripts/gen-sample-gpx.mjs</code> into <code>src/import/__fixtures__/</code>); <code>scripts/gen-geoid.mjs</code></td></tr><tr><td>the OpenFlyover menu (logo), the « Nouveautés » window and its dot</td><td><code>src/ui/AppMenu.tsx</code>, <code>src/ui/AboutDialog.tsx</code>, <code>src/ui/whatsNew.ts</code>, <code>WhatsNewDialog.tsx</code>, <code>Preferences.whatsNewSeen</code> in <code>src/ui/shell.ts</code>, the <code>news</code> domain of <code>src/i18n/</code></td></tr><tr><td>the update check (desktop)</td><td><code>src/platform/updater.ts</code>, <code>src/ui/UpdatesSection.tsx</code> (shown by <code>AboutDialog.tsx</code>), <code>src-tauri/updater.conf.json</code>, <code>src-tauri/src/lib.rs</code>; <a href="Installers">docs/installers.md</a></td></tr><tr><td>languages and flags</td><td><code>src/i18n/languages.ts</code>, <code>src/ui/Flag.tsx</code>, <code>src/ui/LanguageMenu.tsx</code></td></tr><tr><td>the records of the outing (steepest climb, fastest kilometre…)</td><td><code>src/import/records.ts</code> (detection, texts), <code>src/osm/landmarks.ts</code> (<code>recordLandmarks</code>), <code>src/osm/store.ts</code> (<code>publish</code>), <code>src/film/assemble.ts</code> (<code>stopCandidates</code>)</td></tr><tr><td>landmark density, Auto / Toujours / Jamais, the map-and-profile window</td><td><code>src/osm/landmarks.ts</code> (<code>landmarkMode</code>, <code>withMode</code>), <code>src/ui/LandmarkPanel.tsx</code>, <code>LandmarkMap.tsx</code></td></tr><tr><td>keyframes: sliders and mouse writing into keys, multi-selection, the right-click menu</td><td><code>src/scene/usePacing.ts</code> (<code>useKeyedValue</code>), <code>src/ui/KeyControls.tsx</code>, <code>src/scene/FlyoverRig.tsx</code>, <code>filmKeys</code> in the store, <code>onContentContextMenu</code> in the timeline files of <code>src/ui/</code></td></tr><tr><td>snow: when and where it appears, its look</td><td><code>src/weather/snowLine.ts</code> (the rule), <code>src/terrain/snowShader.ts</code> (the white, the ragged limit), <code>src/scene/SnowLayer.tsx</code>, <code>SnowControl</code> in <code>src/ui/SettingsPanel.tsx</code></td></tr><tr><td>glaciers: which are drawn, their look (white, crevasses, edge)</td><td><code>src/osm/glacier.ts</code> (data and limits), <code>src/scene/glacierMesh.ts</code> (mesh), <code>glacierMaterial.ts</code> (the look), <code>GlacierLayer.tsx</code> (on the ground), <code>SNOW_ALBEDO_GLSL</code> and <code>SNOW_NOISE_GLSL</code> in <code>src/terrain/snowShader.ts</code></td></tr><tr><td>cloud cover along the track, cloud shadows</td><td><code>src/weather/sceneClouds.ts</code>, <code>src/scene/cloudShaders.ts</code></td></tr><tr><td>« Couleurs de l’imagerie »: how the map images are graded, « Verdure » included</td><td><code>src/terrain/imageryGradingShader.ts</code> (the formulas, the shader), <code>imageryGrading</code> in <code>src/state/store.ts</code>, <code>MapSettings</code> in <code>src/ui/SettingsPanel.tsx</code></td></tr><tr><td>which imagery is used by default</td><td><code>DEFAULT_SETTINGS.imagerySourceId</code> and <code>addTracks</code> in <code>src/state/store.ts</code>, <code>defaultImageryFor</code> in <code>src/terrain/sources.ts</code>, <code>src/offline/policy.ts</code></td></tr><tr><td>the CI and release workflows</td><td><code>.github/workflows/</code>: the table of <a href="#ci">Continuous integration</a></td></tr><tr><td>third-party licences; data-source terms</td><td><code>THIRD_PARTY_NOTICES.md</code>; <code>docs/sources.md</code></td></tr><tr><td>manual checks on a real GPU</td><td><a href="#manual-checks">Manual checks on a real machine</a></td></tr><tr><td>why a UI rule exists</td><td><code>docs/architecture/interface.md</code>, paragraphs « Primitives » and « Styling »</td></tr><tr><td>the height of the drawn track line (terrain or recorded elevation)</td><td><code>computeDrapedPositions</code> in <code>src/scene/trackLineSet.ts</code> (its tests are in <code>TrackLines.test.tsx</code>); the marker and the camera choose their own height with the same rule: search <code>?? at.ele</code> (<code>flyover/camera.ts</code>, <code>markerAt</code> in <code>filmCamera.ts</code>) and <code>LINE_LIFT_M</code></td></tr><tr><td>the activity of a track, and what it changes</td><td><code>Track.activityType</code>, set by <code>import/gpx.ts</code> (<code>&lt;type&gt;</code>), <code>import/fit.ts</code> (<code>SPORTS</code>), <code>strava/track.ts</code> (<code>stravaActivityType</code>); read by <code>figureOfActivity</code> (<code>scene/markerSettings.ts</code>, first matching pattern wins) and <code>planActivityOf</code> (<code>plan/timing.ts</code>)</td></tr><tr><td>the track style (width, dashes, glow): type, default, validation; the drawn line and its cut at the marker</td><td><code>TrackStyle</code>, <code>DEFAULT_TRACK_STYLE</code>, <code>isValidTrackStyle</code> in <code>src/scene/markerSettings.ts</code>; <code>scene/trackLineStyle.ts</code>, <code>cutTrackLineSet</code> in <code>trackLineSet.ts</code>; the panel <code>TrackStyleSection</code> in <code>src/ui/TrackMarkerSection.tsx</code></td></tr><tr><td>the « Colorer selon » legend (painted into the film, preview and export alike)</td><td><code>trackLegendWidget</code> in <code>src/overlay/draw.ts</code>; its values: <code>trackLegend</code> in <code>src/flyover/trackColor.ts</code>; shown or hidden and its position: « Afficher la légende », « Position de la légende » and « Position libre » (<code>trackLegendShown</code>, <code>trackLegendAnchor</code>, <code>trackLegendFree</code>) in <code>src/ui/TrackMarkerSection.tsx</code></td></tr><tr><td>where a film widget sits</td><td>its <code>anchor</code> in <code>src/overlay/settings.ts</code>, turned into x / y by <code>layoutWidgets</code> (<code>overlay/draw.ts</code>); the three structured styles (Cinéma, Journal de bord, Tableau sportif) use fixed slots in <code>overlay/structures.ts</code></td></tr><tr><td>how a style's colours and the « Couleurs et polices » overrides combine</td><td><code>resolveOverlayTheme</code> in <code>src/overlay/themes.ts</code>: a colour follows the accent only when the style wrote it as the same string as its <code>accent</code>, and the edge and the glow of a panel when they are that accent made more or less transparent (the neon, whose « Couleur du néon » is this accent); tests in <code>src/overlay/settings.test.ts</code></td></tr><tr><td>the poster: layout, drawing, flat map; the start and finish of a track without Three.js</td><td><code>src/poster/layout.ts</code>, <code>draw.ts</code>, <code>view.ts</code> (<code>planFlatMap</code>, <code>renderFlatMap</code>); <code>endpointLabels</code> in <code>src/scene/labelModel.ts</code></td></tr><tr><td>the Strava callback: the domain shown, the desktop redirect</td><td><code>callbackDomain</code> in <code>src/strava/api.ts</code>; <code>src/platform/oauthRedirect.ts</code> (desktop: a free port on <code>127.0.0.1</code>); the tutorial sentences in <code>src/i18n/&lt;lang&gt;/strava.ts</code></td></tr><tr><td>which panel or window is drawn above which (z-index)</td><td>phone sheets: <code>z-10</code> in <code>src/ui/utilities.css</code> (breakpoint <code>BOTTOM_SHEET_QUERY</code> in <code>src/ui/shell.ts</code>); windows: <code>z-1000</code> in <code>src/ui/primitives/Modal.tsx</code></td></tr><tr><td>the express path « Mon film » and the interface modes</td><td><code>src/ui/MyFilmPanel.tsx</code>, <code>PlaybackBar.tsx</code>, <code>uiMode.ts</code>, <code>ModeChoice.tsx</code>; <code>UI_MODES</code> in <code>src/ui/shell.ts</code></td></tr><tr><td>what happens when a part of the screen crashes, or an error is caught by nobody</td><td><code>src/ui/ErrorBoundary.tsx</code> (<code>zone</code>); <code>src/ui/errorToasts.ts</code></td></tr><tr><td>new tries of failed fetches, the loading and failed chips</td><td><code>src/state/retry.ts</code>; <code>FetchChips</code> in <code>src/ui/StatusBar.tsx</code></td></tr><tr><td>request time limits, the import size limit</td><td>the table of <a href="#d-errors">Errors, time limits and retries</a></td></tr><tr><td>the tile workers and their watchdog</td><td><code>src/terrain/tileWorker.ts</code>, <code>tile.worker.ts</code>, <code>tileJob.ts</code></td></tr><tr><td>the search of sections (Ctrl+K), links from a hint to a section</td><td><code>SECTIONS</code>, <code>SectionOpener</code> in <code>src/ui/searchSections.ts</code>; <code>SectionLink</code> in <code>src/ui/PanelSection.tsx</code>; <code>src/ui/SettingsSearch.tsx</code></td></tr><tr><td>the export taken up again after an interruption</td><td><code>src/export/resume/</code>, <code>src/ui/ResumeOffer.tsx</code></td></tr><tr><td>the user guides and the check that keeps them alike</td><td><code>docs/user-guide.html</code>, <code>docs/user-guide.fr.html</code>, <code>scripts/check-user-guides.mjs</code>, <code>guideUrl</code> in <code>src/ui/AppMenu.tsx</code></td></tr></tbody></table>

<a id="unknowns"></a>
### What the repository does not say

Gaps found while writing this handbook. If you learn an answer, write it where the decision lives.

- Why Tauri was chosen over another desktop shell.
- Whether the macOS and Linux desktop builds run correctly: the documents report builds by CI only.
- The exact compatibility rule between the npm and Rust sides of Tauri: read Tauri's release notes at each upgrade.

**Where to look** [docs/how-it-works.html](How-it-works) has a second tour of the concepts. [docs/user-guide.html](User-guide) and [user-guide.fr.html](https://openflyover.github.io/openflyover/docs/user-guide.fr.html) define the terms from the user's side.

**How to modify**

1. When you add a concept to the code, add it here if a newcomer would stumble on it.
2. Keep the French word next to the English one: people search for either.
3. Prefer a pointer to the source of truth over a count or a list copied into prose.

---

*This page has 9 diagrams left out of the wiki: see them in [the original page](https://github.com/OpenFlyOver/openflyover/blob/master/docs/handbook/index.html).*
