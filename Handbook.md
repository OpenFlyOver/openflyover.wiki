# OpenFlyover, from the inside

<a id="about"></a>
## How to use this handbook

This page is for the developer who maintains OpenFlyover.

#### You have never written web code

Read in order. [Part 3](#mental-model) explains each web notion, then shows where it lives here.

#### You know the web

Skip part 3. Read the [repository tour](#repo-tour), the [domains](#domains) and the [recipes](#recipes).

#### Something is broken now

Go to [day-to-day](#day-to-day) (commands, tests, debugging), then to the [pitfalls](#pitfalls).

<a id="other-docs"></a>
### The other documents, and what each is for

<table class="wide"><thead><tr><th>Document</th><th>Use it for</th></tr></thead><tbody><tr><td><a href="Vision"><code>VISION.md</code></a></td><td>Who the app serves, its five promises, how a change is judged.</td></tr><tr><td><a href="Architecture"><code>ARCHITECTURE.md</code></a>, <a href="https://github.com/OpenFlyOver/openflyover/blob/master/docs/architecture"><code>docs/architecture/</code></a></td><td>The design notes: every module, design decision and formula. The first file is the index, the ten others each cover one domain.</td></tr><tr><td><a href="Project-format"><code>docs/project-format.md</code></a></td><td>The project file: fields, units, versions, and the steps to change the format.</td></tr><tr><td><a href="How-it-works"><code>docs/how-it-works.html</code></a></td><td>A short introduction with pictures.</td></tr><tr><td><a href="User-guide"><code>docs/user-guide.html</code></a>, <a href="https://openflyover.github.io/openflyover/docs/user-guide.fr.html"><code>user-guide.fr.html</code></a></td><td>What each screen does, for the person who uses the app.</td></tr><tr><td><a href="Contributing"><code>CONTRIBUTING.md</code></a></td><td>The conventions, and the checks to run before you send a change to <a href="#git">GitHub</a>.</td></tr><tr><td><a href="Changelog"><code>CHANGELOG.md</code></a></td><td>The visible changes of each version.</td></tr><tr><td><a href="Data-sources"><code>docs/sources.md</code></a></td><td>Each data source, its terms of use and how it was checked.</td></tr><tr><td><a href="Deploying"><code>docs/deploying.md</code></a>, <a href="Self-hosting"><code>self-hosting.md</code></a>, <a href="Installers"><code>installers.md</code></a></td><td>Publishing the website, running your own copy, signing and updating the desktop app.</td></tr><tr><td><a href="Benchmark"><code>docs/benchmark.md</code></a>, <a href="https://github.com/OpenFlyOver/openflyover/blob/master/bench"><code>bench/</code></a></td><td>How export speed is measured, and the results.</td></tr><tr><td><a href="https://github.com/OpenFlyOver/openflyover/blob/master/docs/charter.md"><code>docs/charter.md</code></a></td><td>The visual identity: palette, fonts, tone.</td></tr></tbody></table>

**Conventions in this page**

- Paths start at the root of the [repository](#git), the project folder.
- `name()` is a function. `Name` is a type or a [component](#react), a piece of the interface.
- « Guillemets » quote labels of the French interface. French is the reference language of the app.

<a id="genesis"></a>
## What the app is made of

OpenFlyover turns a GPS track (GPX, FIT, IGC, KML or KMZ) into a 3D film. It lays the track on real terrain covered with aerial photos, and a virtual camera flies along it. The user edits the film on a timeline, then exports a video, a still image or a poster.

Everything runs on the user's machine. The app contacts open data services for map tiles, weather and landmarks. A tile is a square piece of the map or of the relief, downloaded on its own. The app contacts Strava and the update server only when the user asks.

<a id="phases"></a>
### The feature areas

- **Tracks**: files, or activities fetched from Strava.
- **Scene**: relief, water, snow, forests, sky, clouds, village lights, and the names of places.
- **Film**: camera, speed, texts, photos, music and keyframes. A keyframe is a value set at one point of the track.
- **Overlay**: counters, titles and mini-map over the 3D image.
- **Projects**: saved files, undo, and presets, which are named sets of settings.
- **Offline use**: tiles downloaded in advance.

The [repository tour](#repo-tour) gives the [folder of each area](#module-files).

<a id="decisions"></a>
### Key decisions, and the reason the repository gives for each

<table class="wide"><thead><tr><th>Decision</th><th>Reason</th><th>Consequence for you</th></tr></thead><tbody><tr><td>No application server</td><td>A server costs money, must be secured and would see the tracks (<a href="How-it-works">how-it-works.html</a>).</td><td>The website is a folder of files. There is no database and no server code to run.</td></tr><tr><td>Open sources without a key</td><td>Project rule (<a href="Contributing"><code>CONTRIBUTING.md</code></a>).</td><td>Follow the <a href="#recipe-source">recipe</a> to add a source.</td></tr><tr><td>One code base for website and desktop</td><td>Both must always work (<code>CONTRIBUTING.md</code>), and both load the same <code>dist/</code> folder, which <a href="#npm-vite">the build</a> produces.</td><td>Files and storage go through <code>getPlatform()</code> (<a href="#platform-abstraction">part 4</a>).</td></tr><tr><td>Each film frame depends only on the progress along the track and the film time</td><td>The export can render any frame alone, and it matches the preview. Only the fade of the <a href="#d-scene">labels</a> looks back.</td><td>Keep no state between frames in <code>src/flyover/</code>, <code>src/overlay/draw.ts</code> or <code>src/film/clock.ts</code>.</td></tr><tr><td>FIT files read by our own code</td><td>The licence of Garmin's own library forbids redistribution (<a href="Data-sources"><code>docs/sources.md</code></a>).</td><td><code>src/import/fit.ts</code> is ours to maintain.</td></tr><tr><td>Settings saved generically</td><td>The save code goes through the list of all settings. A new one is saved and reloaded without any change to <code>src/project/document.ts</code>.</td><td>A new setting needs a type, a default and a control (<a href="#recipe-setting">recipe</a>).</td></tr></tbody></table>

<a id="mental-model"></a>
## The web notions this project uses

<a id="runtime"></a>
### What a web app is

A web app is a set of files that a browser downloads and runs: HTML, CSS, JavaScript, images. The browser also gives the page its services: display, 2D and 3D drawing, sound, video encoding, network and storage.

`index.html` is the only page of the app. It holds an empty element, `<div id="root">`, and loads `src/main.tsx`. That file starts the services shared by the whole app, loads the language, then draws `App` (`src/App.tsx`) into the empty element.

**The event loop.** The browser runs the code of a page on a single thread, the main thread. A thread is one sequence of instructions, run in order. The browser keeps a queue of work: a click, a timer that ends, a response from the network. It takes one item, runs the function registered for it until the function returns, then takes the next.

The same thread draws the screen. While a function computes, the page cannot draw or react to a click. A computation of two seconds freezes the page for two seconds. Long work must therefore be cut into pieces, or moved to a [Web Worker](#workers).

**The sandbox.** A page cannot read a file from its path. The user picks or drops a file, and the browser gives its contents to the page.

**HTTP.** The page and a server talk with HTTP. The page sends a request to a URL, the address of a resource: `https://` (the protocol), the name of the server, then a path. The server sends back a response: a status code, headers and the content. Headers are named values that accompany the content, such as its type.

HTTPS is HTTP with encryption. `localhost`, or `127.0.0.1`, is the name of your own machine. The development server runs there. The function `fetch(url)` sends a request.

<table class="wide"><thead><tr><th>Status code</th><th>Meaning</th></tr></thead><tbody><tr><td>200</td><td>Success. The content follows.</td></tr><tr><td>401, 403</td><td>Access refused: sign-in missing, or not allowed.</td></tr><tr><td>404</td><td>Nothing at this address. A map source may answer this where it has no tile.</td></tr><tr><td>429</td><td>Too many requests. Wait, then ask again.</td></tr><tr><td>500 to 599</td><td>The server failed. The request may work later.</td></tr></tbody></table>

**Requests to other sites (CORS).** By default a page may not read a response that comes from another server. That server must allow it with the response header `Access-Control-Allow-Origin`. This rule is called CORS (cross-origin resource sharing). Every map source must send this header: `docs/sources.md` records the checks.

<a id="languages"></a>
### HTML, CSS, JavaScript, TypeScript

**HTML** describes the content as a tree of elements: a title, a button, a group.

*index.html (three of its lines)*

```
<title>OpenFlyover</title>
<div id="root"></div>
<script type="module" src="/src/main.tsx"></script>
```

`<title>` is an opening tag and `</title>` its closing tag. Together with their content they form an element. `id="root"` is an attribute: a name and a value written in the opening tag. A `div` is a plain container.

In memory the browser keeps the tree as objects, called the DOM (document object model). Changing an object changes the screen.

**CSS** gives the elements their look and position. A stylesheet is a `.css` file that contains rules:

*src/ui/theme.css*

```
.field {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}
```

`.field` is the selector: it says which elements the rule applies to. The dot means a class, a name that an element carries in its `class` attribute. `gap` is a property, followed by its value. `var(--space-1)` reads a value declared elsewhere under that name.

When two rules set the same property, the one with the more precise selector wins. If they are equal, the later one wins.

The logic is written in two languages:

- **JavaScript** is the language browsers run. Its variables have no declared type.
- **TypeScript** is JavaScript with declared types. The code in `src/` is TypeScript, except the [service worker](#service-worker). A `.tsx` file can also contain JSX, the notation of [React](#react).

Notation used in the extracts below:

<table class="wide"><thead><tr><th>Notation</th><th>Meaning</th></tr></thead><tbody><tr><td><code>const x = 1</code>, <code>let x = 1</code></td><td>Declares a variable. <code>const</code> cannot be assigned again, <code>let</code> can.</td></tr><tr><td><code>a === b</code>, <code>a !== b</code></td><td>Equal, not equal. No conversion takes place: <code>1 === "1"</code> is false.</td></tr><tr><td><code>!a</code>, <code>a || b</code>, <code>a &gt;= b</code></td><td>Not <code>a</code>. <code>a</code> or <code>b</code>. <code>a</code> greater than or equal to <code>b</code>.</td></tr><tr><td><code>test ? a : b</code></td><td><code>a</code> if <code>test</code> is true, <code>b</code> otherwise.</td></tr><tr><td><code>case 'fit':</code></td><td>In a <code>switch (x)</code> block: the code to run when <code>x</code> equals <code>'fit'</code>.</td></tr><tr><td><code>null</code>, <code>undefined</code></td><td>No value. <code>null</code> is written on purpose. <code>undefined</code> is what a missing field gives.</td></tr><tr><td><code>(s) =&gt; s.settings</code></td><td>A function written inline: it takes <code>s</code> and returns <code>s.settings</code>.</td></tr><tr><td><code>{ ...a, x: 1 }</code></td><td>A new object with the fields of <code>a</code>, and <code>x</code> set to 1.</td></tr><tr><td><code>{ [key]: value }</code></td><td>An object whose field name is the content of the variable <code>key</code>.</td></tr><tr><td><code>const { a, b } = x</code></td><td>Two variables, filled from the fields <code>a</code> and <code>b</code> of <code>x</code>.</td></tr><tr><td><code>a?.b</code></td><td><code>a.b</code>, or <code>undefined</code> if <code>a</code> is null or undefined.</td></tr><tr><td><code>a ?? b</code></td><td><code>a</code>, or <code>b</code> if <code>a</code> is null or undefined.</td></tr><tr><td><code>ready &amp;&amp; &lt;Labels /&gt;</code></td><td>In <a href="#react">JSX</a>: shows <code>Labels</code> if <code>ready</code> is true, nothing otherwise.</td></tr><tr><td><code>Array.isArray(x)</code></td><td>True if <code>x</code> is a list.</td></tr><tr><td><code>throw new Error("…")</code></td><td>Stops the function with an error, passed up to the first caller that catches it.</td></tr><tr><td><code>create&lt;State&gt;()</code>, <code>Promise&lt;Track&gt;</code></td><td>A type between angle brackets fills in a general type or function. <code>Promise&lt;Track&gt;</code> is a promise whose result is a <code>Track</code>.</td></tr><tr><td><code>`/tiles/${id}`</code></td><td>A string with the value of <code>id</code> inserted.</td></tr></tbody></table>

**Modules.** Each file is a module. Its names are private unless it marks them `export`. Another file brings them in with `import`, giving the path of the file. A path without `./` or `../` names an installed library:

*src/ui/library.ts (three of its imports)*

```
import { create } from 'zustand'
import { useAppStore } from '../state/store'
import type { Track } from '../core/types'
```

`import type` brings in a type only. The compiler requires this form (`verbatimModuleSyntax` in `tsconfig.app.json`).

**Types.** An `interface` lists the fields of an object. A `?` marks a field that may be missing. A `|` separates alternatives: `Track | null` is a track or nothing, and the compiler makes you handle both cases.

*src/core/types.ts (TrackPoint, excerpt)*

```
export interface TrackPoint {
  lon: number
  lat: number
  /** metres, as recorded by the device (may be undefined) */
  ele?: number
  ...
}
```

An object fits a type if it has the required fields. It does not have to name the type. `enum` is forbidden here (`erasableSyntaxOnly`): list the values in a constant array and derive the type from it, as `VIDEO_FPS` does in `src/export/schedule.ts`.

**Types are gone when the program runs.** The build checks them, then removes them. The compiler cannot know what a file contains, so the program must test the data it reads. A project file goes through these tests. `t()` returns a text in the current language (`src/i18n/index.ts`).

*src/project/document.ts (parseProject, excerpt)*

```
if (!isRecord(raw) || raw.format !== PROJECT_FORMAT) {
  throw new Error(t('project.doc.notProject'))
}
const doc = migrateProject(raw)

if (!Array.isArray(doc.tracks)) throw new Error(t('project.doc.tracksMissing'))
```

**Promises, `async` and `await`.** Some results take time: reading a file, downloading a tile. The function returns at once with a promise, an object that will receive the result or an error later. `await` pauses the current function until the promise has its result. The main thread is free meanwhile and handles other events. Only a function marked `async` can use `await`, and it returns a promise itself.

*src/import/index.ts (importFile, excerpt)*

```
case 'fit': {
  // the FIT decoder is loaded on the first .fit file only
  const { parseFit } = await import('./fit')
  return assignColors(await parseFit(await file.arrayBuffer(), file.name), colorIndex)
}
```

An operation can fail. If the code inside `try` raises an error, the `catch` block runs. When a promise fails, `await` raises its error in the same way.

*src/project/document.ts (parseProject, excerpt)*

```
try {
  raw = JSON.parse(text)
} catch {
  throw new Error(t('project.doc.notJson'))
}
```

`JSON.parse` turns text into an object. JSON is a text notation for objects and lists.

Two consequences of `await`. The state of the app can change during an `await`, so read it again afterwards. A long calculation still blocks the page, even in an `async` function.

<a id="git"></a>
### Git and GitHub in this project

Git records the history of the files. GitHub hosts the shared copy at `github.com/OpenFlyOver/openflyover` and runs automatic checks on it.

- **Repository**: the project folder with its whole history. You work in a copy on your machine.
- **Commit**: one saved step of the history, with a message that says what changed.
- **Branch**: a named line of commits. The main one is `master`, and the website is built from it. Each change starts on its own branch.
- **Push**: to send your commits to GitHub.
- **Pull request**: a page on GitHub that proposes to add a branch to `master`. It shows the changes and the results of the checks.
- **Merge**: to add the changes of a branch to another one. `CONTRIBUTING.md` asks for a squash merge, which turns the pull request into a single commit. The history also holds merge commits, which keep each commit of the branch.
- **Tag**: a permanent name for one commit. `v1.8.0` names the commit of version 1.8.0.

<table class="wide"><thead><tr><th>Command</th><th>What it does</th></tr></thead><tbody><tr><td><code>git status</code></td><td>Shows the current branch and the files you changed.</td></tr><tr><td><code>git switch master</code></td><td>Goes to the branch <code>master</code>. The files on disk change to match it.</td></tr><tr><td><code>git switch -c fix/label</code></td><td>Creates the branch <code>fix/label</code> from the current one and goes to it.</td></tr><tr><td><code>git pull</code></td><td>Downloads the new commits of the current branch from GitHub and adds them to yours.</td></tr><tr><td><code>git add src/main.tsx</code></td><td>Selects a changed file for the next commit. <code>git add -A</code> selects all of them.</td></tr><tr><td><code>git commit -m "message"</code></td><td>Records the selected changes on your machine.</td></tr><tr><td><code>git push -u origin fix/label</code></td><td>Sends the branch to GitHub, whose short name is <code>origin</code>. Later pushes of this branch need only <code>git push</code>.</td></tr></tbody></table>

[From an issue to a pull request](#issue-to-pr) gives the full sequence.

<a id="npm-vite"></a>
### npm, package.json, Vite: the build chain

**Node.js** runs JavaScript outside a browser. The project uses it for its tools only: build, tests, scripts. Version 24 or later is required.

**npm** comes with Node.js. It downloads the libraries the project depends on and runs the commands of the project.

<table class="wide"><thead><tr><th>File or folder</th><th>Role</th></tr></thead><tbody><tr><td><code>package.json</code></td><td>Lists the libraries, with the range of versions accepted, and the commands (<code>scripts</code>). <code>npm run lint</code> runs the command named <code>lint</code>.</td></tr><tr><td><code>package-lock.json</code></td><td>The lock file. It records the exact version of every library, including those your libraries need. Commit it, never edit it by hand.</td></tr><tr><td><code>node_modules/</code></td><td>The downloaded libraries. Not committed. You can delete it and run <code>npm ci</code> again.</td></tr></tbody></table>

`npm ci` installs exactly what the lock file says. Use `npm install` only to add or upgrade a library, because it rewrites the lock file.

**Vite** turns the source into what the browser runs. A browser cannot read TypeScript, and hundreds of small files load slowly. Vite works in two ways:

- `npm run dev` starts a local server at `http://127.0.0.1:5173`. It converts each file when the browser asks for it, and updates the page when you save. It does not check types.
- `npm run build` first checks the types with `tsc`, the TypeScript compiler. Vite then groups the code into a few compressed files in `dist/`. This folder is the finished website.

<a id="build-flow"></a>
*The build pipeline, from the source to the website and the desktop app. Scroll the diagram sideways to see all of it.*

**Chunks.** A normal `import` loads with the page. `import('./fit')`, written as a call, loads the module when that line runs and returns a promise. Vite puts such a module in a separate file, called a chunk. The 3D scene and the export panel load this way, so the first screen appears sooner.

`vite.config.ts` configures the build. A Vite plugin is a set of functions that Vite calls at given steps of the build. Three are written for this project:

- `atmosphereAssets()` copies the sky and cloud textures from `node_modules/@takram/` into `dist/`.
- `serviceWorker()` builds the [service worker](#service-worker).
- `siteCsp()` writes the security policy of the official website ([security model](#rust-security)).

Two more tools work on the source. `npm run lint` starts the linter (oxlint), a program that reads the code without running it and reports likely mistakes. `npm run format` starts the formatter (oxfmt), which lays out the code. [Day-to-day](#day-to-day) lists all commands.

<a id="react"></a>
### React: components, props, state, hooks, effects

React is the library that builds the interface. You write functions that return what the screen must show for the current data. When the data changes, React calls the function again, compares the result with the previous one, and updates only the elements that differ.

- **Component**: a function that returns a piece of interface. Its name starts with a capital. Another component uses it as a tag: `<Timeline />`.
- **JSX**: the notation for that piece of interface. It looks like HTML inside the code. Braces insert a value: `value={nightLightEv}`.
- **Props**: the values a component receives from the one that uses it, written as attributes. A component never changes its own props. It calls a function it received, such as `onChange`.
- **State**: data that changes over time and that the screen depends on. `const [value, setValue] = useState(0)` creates state private to one component. `value` is the current value, 0 at first. `setValue(5)` replaces it and causes a new render. Shared state is in the [store](#state).
- **Render**: one call of the component function. A change of its state or props causes a new render, often called a re-render. A render only computes. It must not start a download or a timer.
- **Hook**: a function whose name starts with `use`. Local variables disappear at the end of each render. A hook lets the component keep something between two renders.

This extract reads one setting and shows a slider that changes it.

*src/ui/SettingsPanel.tsx (LightSettings, excerpt)*

```
const nightLightEv = useAppStore((s) => s.settings.nightLightEv)
const setSetting = useAppStore((s) => s.setSetting)
...
<RangeField
  label={t('light.atmosphere.nightLight')}
  ...
  value={nightLightEv}
  onChange={(ev) => setSetting('nightLightEv', ev)}
/>
```

When the user moves the slider, `onChange` writes the new value in the store. React then renders the component again with that value.

**Effects.** Work that is not a computation of the screen goes in `useEffect(fn, deps)`. React runs `fn` after the render, and again each time a value of the list `deps` has changed. `fn` can return a cleanup function. React calls it before the next run and when the component leaves the screen.

*src/scene/BoundaryLayer.tsx (excerpt)*

```
useEffect(() => {
  if (!bounds || boundaries.length === 0) return
  setLabelSource(LABEL_SOURCE, boundaryLabels(boundaries, centroid(bounds)))
  return () => setLabelSource(LABEL_SOURCE, [])
}, [boundaries, bounds])
```

Here the cleanup removes the labels it added. In development React runs each effect twice at the start, to reveal a missing cleanup.

Two other hooks are common. `useMemo` keeps a computed value until its inputs change. `useRef` keeps a value whose change causes no render.

Two rules avoid most bugs:

- **Never modify an object of the state. Replace it.** React checks whether it received a different object. It does not compare the contents. A field changed in place leaves the screen as it was.
- **Call hooks at the top of the component**, never inside an `if` or a loop. React recognises them by their order. `npm run lint` checks this rule.

<a id="state"></a>
### State management: one store, selectors, pure modules

Many components need the same data: the tracks, the settings, the position in the film. This data lives in a **store**, one object outside the components that warns its readers when it changes. The library is zustand. The main store is `useAppStore`, in `src/state/store.ts`.

**Reading.** A component calls `useAppStore` with a selector, a function that picks one value: `useAppStore((s) => s.settings.exposureEv)`. The component renders again only when this value changes. Code outside components reads once with `useAppStore.getState()`.

**Changing.** The store also holds the functions that change it. This one changes a setting:

*src/state/store.ts*

```
setSetting(key, value) {
  set({ settings: { ...get().settings, [key]: value } })
},
```

The library supplies `get()`, which reads the store, and `set()`, which replaces the fields it receives. This function builds a new `settings` object and leaves the old one untouched. Undo (`src/project/history.ts`) keeps the old values.

<a id="state-flow"></a>
*Data flows one way. A gesture writes to the store. The interface, the 3D scene, the undo history and the project file read from it. Scroll the diagram sideways to see all of it.*

Where to put a new piece of data:

<table class="wide"><thead><tr><th>Data</th><th>Place</th></tr></thead><tbody><tr><td>Part of the project: saved and undone</td><td><code>settings</code> in <code>useAppStore</code></td></tr><tr><td>Temporary: progress, download status, open dialog</td><td>A small store beside the code that owns it, such as <code>src/weather/store.ts</code>. About thirty exist.</td></tr><tr><td>A preference of the device: theme, language</td><td><code>usePreferences</code> in <code>src/ui/preferences.ts</code></td></tr><tr><td>Used by one component only</td><td><code>useState</code> in that component</td></tr></tbody></table>

Calculations live apart from the interface, in **pure modules**: `src/geo/`, `src/flyover/` and most of `src/film/`. Their functions are pure: they depend only on their arguments and change nothing else, so tests can call them without a browser.

<a id="three"></a>
### Three.js, react-three-fiber, WebGL, the render loop

**WebGL** is the part of the browser that gives access to the graphics card (GPU). It draws triangles, with images called textures laid on them. Small programs called shaders run on the GPU and compute the position and the colour of each point.

**three.js** is a library above WebGL. You describe a **scene**: a tree of objects. A visible object is a mesh, that is a shape (geometry) and an appearance (material). A **camera** has a position, a direction and a viewing angle. The renderer draws what the camera sees. One drawn image is a frame.

**react-three-fiber** connects the two libraries: React components describe the objects of the scene. The component `Canvas` creates the drawing surface, the renderer and the camera. The root of the 3D view is `src/scene/FlyoverCanvas.tsx`:

*src/scene/FlyoverCanvas.tsx (excerpt, layers left out)*

```
<Canvas gl={gl} camera={CAMERA} frameloop="demand" ...>
  {hasTracks && (
    <TerrainLayer>
      <TrackLines />
      <WaterLayer />
      <FlyoverRig />
      ...
    </TerrainLayer>
  )}
</Canvas>
```

`TerrainLayer` creates the terrain engine (`src/terrain/engine.ts`) and gives it to the layers inside it. `FlyoverRig` moves the camera and the marker.

**The render loop.** To show movement, the page draws a new frame up to 60 times a second. Before each frame, react-three-fiber calls the functions registered with `useFrame`. They update the scene: move the camera, change a colour. This one notices when the camera rises above the clouds:

*src/scene/AtmosphereLayer.tsx (excerpt)*

```
useFrame(({ camera }) => {
  const y = camera.position.y
  const above = aboveClouds ? y >= 0.9 * CLOUD_FADE_TO_M : y > CLOUD_FADE_TO_M
  if (above === aboveClouds) return
  setAboveClouds(above)
  ...
  wakeScene()
})
```

- **Frames are drawn on demand.** `src/scene/renderOnDemand.ts` asks for frames while the film plays, tiles load or a store it watches changes. A still view is not redrawn, which saves energy. If your change does not show until you move the view, call `wakeScene()`.
- **`useFrame` functions read `useAppStore.getState()`.** The playback position changes at each frame. Reading it with a selector would render the component 60 times a second.
- **During an export the loop stops.** `src/export/ExportController.tsx` draws each frame itself, once its terrain is loaded.

<a id="render-pipeline"></a>
*One frame. The preview and the export compute the image the same way. The export also waits for the terrain and encodes the result. Scroll the diagram sideways to see all of it.*

<a id="canvas2d"></a>
### Canvas 2D and OffscreenCanvas

A `<canvas>` element is a rectangle of pixels that code draws on. `getContext('2d')` returns its context, the object with the drawing functions for shapes, text and images. An `OffscreenCanvas` works the same way and is never shown. This function covers the image with a colour:

*src/overlay/compose.ts*

```
function drawDip({ ctx, size }: Painter, dip: TransitionDip): void {
  ctx.save()
  ctx.globalAlpha = dip.alpha
  ctx.fillStyle = dip.color
  ctx.fillRect(0, 0, size.width, size.height)
  ctx.restore()
}
```

The function receives one `Painter` object and reads its fields `ctx` and `size`. `void` means that it returns nothing. `save` records the drawing state, such as colour and opacity, and `restore` brings it back.

`drawOverlay`, in the same file, draws the whole overlay: titles, counters, mini-map. The preview calls it on a transparent canvas above the 3D view. The export calls it on the film image.

<a id="workers"></a>
### Web Workers: the tile pool and a timer

A Web Worker is a script that runs on another thread, so its computations do not freeze the page. It has no access to the interface or to the store. The page and the worker exchange messages: one calls `postMessage(data)`, the other receives the data in its `onmessage` function. The project starts two kinds:

- **Tile workers.** `src/terrain/tileWorker.ts` starts up to four and sends them tiles. `src/terrain/tile.worker.ts` runs in each one: it decodes the elevations and builds the mesh. If the workers fail, the page does the work itself.
- **A timer worker** (`createWorkerSleep` in `src/export/capture.ts`). Browsers slow the timers of a hidden page to one tick a second. The export uses the timer of a worker, which keeps its speed.

<a id="storage"></a>
### Storage in the browser, and what replaces it on the desktop

The browser gives each website its own storage on the device. Another website cannot read it. The app uses five kinds:

<table class="wide"><thead><tr><th>Storage</th><th>What it is</th><th>Used for</th></tr></thead><tbody><tr><td><code>localStorage</code></td><td>Pairs of a name and a text, a few megabytes at most</td><td>Preferences, presets, export history, weather and landmark caches (copies that avoid a new download). Always through <code>getPlatform().storage</code>. Names start with <code>openflyover.</code></td></tr><tr><td>Cache Storage</td><td>Responses of a server, kept by address</td><td>Offline tiles, « Mes projets », the files of the website. Needs HTTPS or localhost.</td></tr><tr><td>Origin private file system</td><td>A folder of files, invisible to the user</td><td>The parts of an unfinished export (<code>src/export/resume/storage.ts</code>).</td></tr><tr><td>IndexedDB</td><td>A database of objects. It can keep a link to a file the user picked</td><td>The links between « Mes projets » and their files on disk (<code>projectFiles</code> in <code>src/platform/web.ts</code>).</td></tr><tr><td><code>sessionStorage</code></td><td>Pairs of a name and a text, deleted when the tab closes</td><td>The mark that an export was interrupted (<code>src/export/guard.ts</code>).</td></tr></tbody></table>

The desktop app also uses `localStorage`. It keeps offline tiles and projects as ordinary files, in `tiles/` and `projects/` under its data folder. A user who clears the data of the website deletes all of the above. Only a project file saved to disk is safe.

<a id="service-worker"></a>
### The service worker (website only)

A service worker is a script that the browser installs for a website and keeps after the page closes. The browser passes it each request of the page. It can answer with a stored copy instead of using the network. With it the website opens offline and can be installed as an app.

- `src/platform/serviceWorker.js` holds the code. The build turns it into `dist/sw.js` and adds the list of files to store.
- `src/platform/webApp.ts` registers it, only in the built website served over HTTPS or localhost. It does not run with `npm run dev`.
- It ignores requests to other servers. Map tiles have their own cache (`src/offline/`).
- After a release, an open page keeps the old version. « Nouvelle version disponible » offers to reload.

<a id="webcodecs"></a>
### WebCodecs, mediabunny and the audio pipeline

A video file contains two layers. The codec, such as H.264, compresses the images. The container, such as MP4, stores the compressed images and the sound with their times. **WebCodecs** is the part of the browser that compresses, on the graphics card when possible. It does not write files. The **mediabunny** library does: it builds the MP4 or WebM file.

- `src/export/encoder.ts` picks the codec from the extension of the file. For `.mp4` it tries H.264, then HEVC. For `.webm` it tries VP9, then VP8. It looks for a hardware encoder first. The user can also choose the codec, which is the only way to get AV1.
- `src/film/audio.ts` mixes the soundtrack over the exact length of the film ([export pipeline](#d-export)).
- `src/export/nativeEncoder.ts` replaces WebCodecs on the Linux desktop, where it is missing. It sends uncompressed frames, through Rust, to `ffmpeg`, a free video conversion program installed on the machine.

<a id="ui-layer"></a>
### The UI layer: Tailwind, HeroUI and React Aria

**Tailwind CSS** replaces most hand-written CSS with small classes that each set one thing. `flex` puts the children in a row, `gap-2` spaces them, `text-hint` sets the text size. You write them in the `className` attribute of an element. The build generates the CSS of the classes it finds. A prefix adds a condition: `hover:` under the mouse, `touch:` on a touch screen.

A combination that several components share gets a name in `src/ui/utilities.css`:

*src/ui/utilities.css*

```
@utility type-label {
  @apply text-body font-medium text-text-1;
}
```

`@utility` creates the class `type-label`. `@apply` copies into it what the three listed classes set: size, weight and colour of the text.

**Tokens** are the named colours, fonts and sizes of the project. `src/ui/theme.css` declares them once. Declaring `--color-ink` creates the class `bg-ink`. The dark theme gives other values to the same names.

**HeroUI** is a library of ready-made controls: buttons, menus, sliders. It relies on **React Aria**, which handles the keyboard, the focus (the control that receives the keys) and screen readers. These programs read the screen aloud for blind people. `src/ui/primitives/` wraps each control once, with the look of the project. Screens import from there, never from `@heroui/react`.

The other rules are in the design notes: [interface.md](Architecture-interface), paragraphs « Primitives » and « Styling ».

**Where to look**

- State: `Settings`, `DEFAULT_SETTINGS` and `AppState` in `src/state/store.ts`.
- Gestures that change the project: `src/ui/projectActions.ts`, `src/ui/importFlow.ts`, `editFilm` in `src/scene/usePacing.ts`.

**How to modify**

- **Change a colour or a size**: edit the token, not the component ([recipe](#recipe-palette)).
- **Add a small store**: write `create<State>()(…)` in its module. If its changes must redraw the 3D view, subscribe to it in `src/scene/renderOnDemand.ts`.

<a id="rust-tauri"></a>
## The Rust and Tauri part

The desktop app is a native window around the same `dist/` folder. Its Rust code lives in `src-tauri/`. Rust adds what a web page cannot do:

- write to any file the user picked, on every system;
- open a project or a track with a double-click;
- encode video on Linux with `ffmpeg`;
- render a folder of tracks from a terminal, the window where you type commands;
- read the memory and processor load of the machine.

<a id="tauri-concepts"></a>
### What Tauri does

**Tauri** is a framework that turns a website into a desktop app. Two programs run side by side:

- **The web view** shows the page and runs its code. It is the browser engine of the system: WebView2 on Windows, WebKit on macOS, WebKitGTK on Linux.
- **The Rust process** creates the window. It has normal access to files, programs and the machine.

To reach the system, the page asks the Rust process to run a **command**, a Rust function marked `#[tauri::command]`. The page calls `invoke` with the name of the command and its arguments. Tauri carries the request to Rust and the answer back, so `invoke` returns a promise. Both sides of one command:

*src-tauri/src/video.rs*

```
#[tauri::command]
pub async fn video_available() -> bool {
    Command::new("ffmpeg")
        .arg("-version")
        .stdin(Stdio::null())
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .status()
        .is_ok_and(|status| status.success())
}
```

- `#[tauri::command]` marks the function as callable from the page.
- `pub` makes it visible to the other files. `async` lets the window respond while it waits. `-> bool` is the type of the answer.
- `Command::new("ffmpeg").arg("-version")` prepares the command line `ffmpeg -version`. Here `Command` is the Rust type that starts a program.
- The three `Stdio::null()` lines cut the input and the messages of that program.
- `.status()` starts it and waits for its end. The result is an exit status, or an error if the program does not exist.
- `.is_ok_and(…)` gives true if there is no error and the program succeeded. `|status| …` is a function written inline.
- The last expression has no semicolon: it is the value the function returns.

*src/export/nativeEncoder.ts (nativeVideoAvailable, excerpt)*

```
return (await invoke('video_available')) === true
```

Tauri refuses any command that `src-tauri/capabilities/default.json` does not allow.

<table class="wide"><thead><tr><th>Term</th><th>Meaning</th></tr></thead><tbody><tr><td>Rust</td><td>A compiled language. Its compiler rejects most memory errors, such as using freed memory.</td></tr><tr><td>Cargo</td><td>The tool that downloads the Rust libraries, compiles and runs the tests. A library is called a crate. <code>Cargo.toml</code> lists them, <code>Cargo.lock</code> records the exact versions, <code>target/</code> holds the result.</td></tr><tr><td><code>Result&lt;T, E&gt;</code></td><td>The type of an operation that can fail. It holds <code>Ok(value)</code> of type <code>T</code>, or <code>Err(error)</code> of type <code>E</code>. <code>?</code> after a call returns the error at once if there is one.</td></tr><tr><td><code>Option&lt;T&gt;</code></td><td>The type of a value that can be absent: <code>Some(value)</code> or <code>None</code>.</td></tr><tr><td>Tauri plugin</td><td>A library that adds ready-made commands: dialogs, files, opening a link.</td></tr></tbody></table>

<a id="rust-contents"></a>
### What is in `src-tauri/`

Paths in this table start at `src-tauri/`.

<table class="wide"><thead><tr><th>File</th><th>What it does</th></tr></thead><tbody><tr><td><code>src/main.rs</code>, <code>src/lib.rs</code></td><td>Entry point. <code>run()</code> registers the plugins and the commands, then opens the window.</td></tr><tr><td><code>src/video.rs</code></td><td>Starts <code>ffmpeg</code> and sends it raw frames through its standard input, the channel a program reads data from. For MP4 it tries the graphics card first, then <code>libx264</code>, which runs on the processor.</td></tr><tr><td><code>src/cli.rs</code></td><td>Command-line rendering: <code>--rendu</code>, <code>--sortie</code>, <code>--prereglage</code>, <code>--formats</code>. Exit code 0 for success, 1 for a failed film, 2 for a bad command.</td></tr><tr><td><code>src/opened.rs</code></td><td>Queues the files the system opens with the app.</td></tr><tr><td><code>src/system.rs</code></td><td>Memory and processor load.</td></tr><tr><td><code>build.rs</code></td><td>Lists the commands in <code>COMMANDS</code>. The build writes one permission file per command in <code>permissions/autogenerated/</code>.</td></tr><tr><td><code>tauri.conf.json</code></td><td>Version, window, security policy, installers, file types. <code>tauri.macos.conf.json</code> changes the window on macOS.</td></tr><tr><td><code>updater.conf.json</code></td><td>Update key and address. Merged only into builds that have the signing key. Without it the app cannot update itself.</td></tr><tr><td><code>capabilities/default.json</code></td><td>The permissions of the page. Its <code>description</code> explains each one.</td></tr><tr><td><code>installer/</code>, <code>icons/</code>, <code>mime/</code></td><td>Images and licence pages of the installers, icons, the Linux file type.</td></tr></tbody></table>

<a id="platform-abstraction"></a>
### How the web code talks to it: the platform layer

`getPlatform()` (`src/platform/index.ts`) returns a `Platform`, an interface declared in `src/platform/platform.ts`. It has two implementations:

- `src/platform/web.ts`: file picker, download, `localStorage`, Cache Storage;
- `src/platform/desktop.ts`: native dialogs and the file plugin.

`Platform` covers file dialogs, saving, streaming a film to disk, stored values, offline tiles and « Mes projets ». Members marked `?` may be missing: `revealFile` exists on the desktop only. `capabilities` says what the platform can do.

Use `getPlatform()` for every file and every stored value. A few features that exist only on the desktop call Tauri directly, such as `src/export/nativeEncoder.ts`. They load it with `import()`, so the website does not load it at start.

<a id="desktop-flow"></a>
*The website and the desktop app share everything above the platform layer. Scroll the diagram sideways to see all of it.*

<a id="rust-commands"></a>
### The ten commands, and who calls them

<table class="wide"><thead><tr><th>Command (Rust)</th><th>Called from</th><th>Purpose</th></tr></thead><tbody><tr><td><code>video_available</code></td><td><code>src/export/nativeEncoder.ts</code></td><td>Is <code>ffmpeg</code> installed?</td></tr><tr><td><code>video_sound</code>, <code>video_open</code>, <code>video_frame</code>, <code>video_finish</code>, <code>video_cancel</code></td><td><code>src/export/nativeEncoder.ts</code></td><td>Hand over the soundtrack, start <code>ffmpeg</code>, send one frame per call, finish, or cancel.</td></tr><tr><td><code>cli_render</code>, <code>cli_exit</code></td><td><code>src/export/cliRender.ts</code></td><td>Read the command-line request, quit with a code.</td></tr><tr><td><code>opened_files</code></td><td><code>src/platform/openedFiles.ts</code></td><td>Paths of the files the system opened with the app.</td></tr><tr><td><code>system_stats</code></td><td><code>src/ui/AboutDialog.tsx</code></td><td>Memory and processor load, in « À propos et mises à jour ».</td></tr></tbody></table>

<a id="rust-security"></a>
### Security model

On the desktop the page may read and write only:

- files and folders the user picked in a dialog (`tauri-plugin-persisted-scope` remembers them between sessions);
- files the system opened with the app;
- the two folders of the command line;
- `tiles/` and `projects/` in the data folder of the app.

The content security policy (CSP) lists the hosts the page may contact. It is the `csp` block of `src-tauri/tauri.conf.json`. The official website uses the same list, through `siteCsp()` in `vite.config.ts`. **Add each new host there.** Otherwise the host works with `npm run dev` and is blocked in the desktop app and on the official website.

<a id="rust-build"></a>
### Building, testing, shipping the desktop app

- **Install** Rust 1.95 or later and the system libraries ([prerequisites](#install)).
- **Run**: `npm run tauri:dev` starts Vite, compiles the Rust code and opens the window.
- **Build**: `npm run tauri:build` writes the installers of the current system to `src-tauri/target/release/bundle/`.
- **Test**: `cargo test --locked` in `src-tauri/`. It needs a `dist/` folder, so run `npm run build` first. The end-to-end tests do not cover the desktop app.
- **Ship**: follow the [release procedure](#release). [`docs/installers.md`](Installers) covers signing and updates.

**What has been run**

According to [`docs/deploying.md`](Deploying), the desktop app has been run on Windows only. Treat macOS and Linux behaviour as unverified.

**Where to look**

- Something is refused: `src-tauri/capabilities/default.json`, then the `csp` of `src-tauri/tauri.conf.json`.
- The design notes: [desktop-mobile.md « Desktop application »](Architecture-desktop-mobile#desktop-application).

**How to modify: add a Rust command**

1. Write `#[tauri::command] pub fn my_command(…)` in a file of `src-tauri/src/`.
2. Add it to `generate_handler!` in `src-tauri/src/lib.rs`.
3. Add its name to `COMMANDS` in `src-tauri/build.rs`.
4. Build. Commit the new file of `src-tauri/permissions/autogenerated/`.
5. Add `"allow-my-command"`, with dashes, to `src-tauri/capabilities/default.json`.
6. Call `invoke('my_command', args)` as `src/export/nativeEncoder.ts` does.
7. Run `cargo test --locked`, then try it in the window of `npm run tauri:dev`.

<a id="repo-tour"></a>
## Repository tour

The web app, the desktop app and the tests share the code of `src/`. This part and the next use the words of part 3: [component, hook](#react), [store, selector, pure function](#state), [shader, mesh, frame](#three).

<a id="tree"></a>
### The top level

<table class="wide"><thead><tr><th>Path</th><th>What it holds</th></tr></thead><tbody><tr><td><code>index.html</code>, <code>vite.config.ts</code></td><td>The page that loads the app, and its build.</td></tr><tr><td><code>package.json</code>, <code>.nvmrc</code></td><td>The commands, the dependencies and the Node.js version (24).</td></tr><tr><td><code>package-lock.json</code></td><td>The lock file: the exact version of every package.</td></tr><tr><td><code>tsconfig.json</code>, <code>tsconfig.app.json</code>, <code>tsconfig.node.json</code></td><td>TypeScript settings: one set for the app, one for the build scripts.</td></tr><tr><td><code>.oxlintrc.json</code>, <code>.oxfmtrc.json</code></td><td>Rules of the linter and of the formatter. The first file holds the import rule between folders.</td></tr><tr><td><code>ARCHITECTURE.md</code>, <code>docs/architecture/</code></td><td>An index and ten design notes: the reasons and the figures behind the code.</td></tr><tr><td><code>CHANGELOG.md</code>, <code>README.md</code>, <code>CONTRIBUTING.md</code>, <code>VISION.md</code></td><td>The versions, the introduction, how to contribute, the aim of the project.</td></tr><tr><td><code>src/</code></td><td>The app, in TypeScript. See <a href="#module-files">the folders of src/</a>.</td></tr><tr><td><code>src-tauri/</code></td><td>The desktop app, in Rust. <code>src-tauri/src/lib.rs</code> starts it, <code>src-tauri/tauri.conf.json</code> configures it. See <a href="#rust-contents">its contents</a>.</td></tr><tr><td><code>public/</code></td><td>Files served as they are: fonts, icons, 3D models of the marker, the sample track.</td></tr><tr><td><code>e2e/</code></td><td><a href="#e2e">End-to-end tests</a>: <code>run.mjs</code> runs in Chromium, <code>webkit.mjs</code> in Safari's engine.</td></tr><tr><td><code>bench/</code></td><td>Two reference projects that measure the export: <code>computer.opnflvr</code> and <code>phone.opnflvr</code>. <code>docs/benchmark.md</code> gives the method.</td></tr><tr><td><code>scripts/</code></td><td>Checks and generators (table below).</td></tr><tr><td><code>docs/</code></td><td>The user guides, this handbook, the design notes, <code>project-format.md</code>, <code>sources.md</code>, <code>installers.md</code>, <code>deploying.md</code> and <code>self-hosting.md</code>.</td></tr><tr><td><code>.github/workflows/</code></td><td>Jobs that GitHub runs (table below).</td></tr></tbody></table>

The files of `scripts/`:

<table class="wide"><thead><tr><th>Script</th><th>Role</th></tr></thead><tbody><tr><td><code>check-architecture.mjs</code></td><td>Fails when the design notes cite a file that no longer exists.</td></tr><tr><td><code>check-bundle-size.mjs</code></td><td>Fails when the first screen of the site goes over its size budget.</td></tr><tr><td><code>check-user-guides.mjs</code></td><td>Checks that the French and English user guides have the same structure.</td></tr><tr><td><code>wiki.mjs</code></td><td>Builds the GitHub wiki from <code>docs/</code>.</td></tr><tr><td><code>gen-geoid.mjs</code>, <code>gen-sample-gpx.mjs</code>, <code>icons.mjs</code></td><td>Write generated files: the geoid grid, a test track, the icons.</td></tr><tr><td><code>installer-assets.mjs</code>, <code>installer-license.mjs</code>, <code>third-party-notices.mjs</code></td><td>Prepare the images and the licence texts of the installers.</td></tr></tbody></table>

The jobs of `.github/workflows/`:

<table class="wide"><thead><tr><th>File</th><th>Role</th></tr></thead><tbody><tr><td><code>ci.yml</code></td><td>Lint, unit tests, build, and the Rust checks when <code>src-tauri/</code> changes.</td></tr><tr><td><code>e2e.yml</code></td><td>Browser scenarios.</td></tr><tr><td><code>pages.yml</code></td><td>Publishes the website on each push to <code>master</code>.</td></tr><tr><td><code>desktop.yml</code></td><td>Builds the installers. A <code>v*</code> tag publishes them.</td></tr><tr><td><code>release-pr.yml</code>, <code>release-tag.yml</code></td><td>Prepare a version, then tag it.</td></tr><tr><td><code>security.yml</code></td><td>Looks for known flaws in the code and in the dependencies.</td></tr><tr><td><code>dependabot.yml</code>, <code>links.yml</code>, <code>wiki.yml</code></td><td>Dependency updates, dead links, wiki.</td></tr></tbody></table>

<a id="module-map"></a>
### The layers of src/

`src/` has 20 folders in five layers, from the bottom up.

<table class="wide"><thead><tr><th>Layer</th><th>Folders</th></tr></thead><tbody><tr><td>Foundations</td><td><code>core</code>, <code>geo</code>, <code>i18n</code></td></tr><tr><td>Data and platform</td><td><code>import</code>, <code>terrain</code>, <code>osm</code>, <code>weather</code>, <code>plan</code>, <code>strava</code>, <code>offline</code>, <code>platform</code></td></tr><tr><td>Film: the clock and the camera, no drawing</td><td><code>flyover</code>, <code>film</code></td></tr><tr><td>Shared state</td><td><code>state</code></td></tr><tr><td>Outputs and interface</td><td><code>scene</code>, <code>overlay</code>, <code>poster</code>, <code>export</code>, <code>project</code>, <code>ui</code></td></tr></tbody></table>

<a id="module-table"></a>
### The import rule between folders

A lower layer does not import a higher one. `npm run lint` enforces the table below on the production files. Test files are exempt.

<table class="wide"><thead><tr><th>Files in</th><th>May not import</th></tr></thead><tbody><tr><td><code>i18n</code></td><td>Any other folder of <code>src/</code></td></tr><tr><td><code>core</code></td><td>Any other folder, except <code>i18n</code></td></tr><tr><td><code>geo</code></td><td>Any other folder, except <code>core</code></td></tr><tr><td><code>import</code>, <code>terrain</code>, <code>weather</code>, <code>osm</code>, <code>plan</code>, <code>strava</code>, <code>offline</code>, <code>platform</code></td><td><code>film</code>, <code>overlay</code>, <code>scene</code>, <code>state</code>, <code>project</code>, <code>export</code>, <code>poster</code>, <code>ui</code></td></tr><tr><td><code>flyover</code>, <code>film</code></td><td><code>scene</code>, <code>state</code>, <code>project</code>, <code>export</code>, <code>poster</code>, <code>ui</code></td></tr><tr><td><code>state</code></td><td><code>project</code>, <code>ui</code></td></tr><tr><td><code>scene</code>, <code>overlay</code>, <code>poster</code>, <code>export</code>, <code>project</code>, <code>ui</code></td><td>No limit</td></tr></tbody></table>

One import goes upward by design: `film` uses types and helpers of `overlay`. Ten files break the table, for example `src/osm/store.ts` and `src/film/autoFilm.ts`. `.oxlintrc.json` lists them, each with its reason. Do not add one: move the shared function to a lower folder.

`geo/`, `import/` and `terrain/` also stay free of React, so that a worker or a test can run them. Design notes: [Layers](Architecture-overview#layers).

<a id="module-files"></a>
### The folders of src/

Most files start with a comment that states their role. Unit tests sit next to the code (`*.test.ts`).

<table class="wide"><thead><tr><th>Folder</th><th>Role</th><th>Open first</th></tr></thead><tbody><tr><td><code>core</code></td><td>Shared types, number helpers, error messages, limits per device, colour harmonies.</td><td><code>types.ts</code>, <code>deviceBudget.ts</code>, <code>harmonies.ts</code></td></tr><tr><td><code>import</code></td><td>Reads a track file and computes its figures. <code>tools/</code> holds the track tools.</td><td><code>index.ts</code>, <code>gpx.ts</code>, <code>stats.ts</code></td></tr><tr><td><code>geo</code></td><td>Converts between degrees, Earth-centred metres, local metres and tiles.</td><td><code>ellipsoid.ts</code>, <code>mercator.ts</code>, <code>lonLat.ts</code></td></tr><tr><td><code>terrain</code></td><td>Lists the tile servers, fetches the tiles, chooses their detail and builds the relief.</td><td><code>sources.ts</code>, <code>engine.ts</code>, <code>fetch.ts</code></td></tr><tr><td><code>osm</code></td><td>Landmarks, water, forests, glaciers, regions, boundaries and summits, mostly from OpenStreetMap.</td><td><code>overpass.ts</code>, <code>store.ts</code>, <code>landmarks.ts</code></td></tr><tr><td><code>weather</code></td><td>Weather of the outing, and its effect on the scene: haze, clouds, snow.</td><td><code>openMeteo.ts</code>, <code>store.ts</code>, <code>sceneWeather.ts</code></td></tr><tr><td><code>flyover</code></td><td>Path of the marker, speed along the track, camera, sun, nights, climbs, race.</td><td><code>camera.ts</code>, <code>filmCamera.ts</code>, <code>pacing.ts</code></td></tr><tr><td><code>film</code></td><td>The film model, its clock, the edits of the timeline, photos, videos and sound.</td><td><code>model.ts</code>, <code>clock.ts</code>, <code>timeline.ts</code></td></tr><tr><td><code>scene</code></td><td>The 3D view: relief, track, marker, labels, sky, clouds, looks.</td><td><code>FlyoverCanvas.tsx</code>, <code>TerrainLayer.tsx</code>, <code>FlyoverRig.tsx</code></td></tr><tr><td><code>overlay</code></td><td>Titles, counters, profile, map and photos drawn in 2D over the film.</td><td><code>compose.ts</code>, <code>settings.ts</code>, <code>themes.ts</code></td></tr><tr><td><code>export</code></td><td>Turns the project into a video, images or a queue of films.</td><td><code>ExportController.tsx</code>, <code>schedule.ts</code>, <code>encoder.ts</code></td></tr><tr><td><code>poster</code></td><td>A printable image of the outing.</td><td><code>layout.ts</code>, <code>draw.ts</code>, <code>PosterPanel.tsx</code></td></tr><tr><td><code>plan</code></td><td>Estimated times for a route with no recorded time.</td><td><code>timing.ts</code></td></tr><tr><td><code>offline</code></td><td>Selects and downloads the tiles of an area for use without network.</td><td><code>plan.ts</code>, <code>policy.ts</code>, <code>download.ts</code></td></tr><tr><td><code>project</code></td><td>Project file, its migrations, presets, harmonies and undo.</td><td><code>document.ts</code>, <code>apply.ts</code>, <code>history.ts</code></td></tr><tr><td><code>platform</code></td><td>Files, storage and windows, for the browser and for the desktop.</td><td><code>platform.ts</code>, <code>web.ts</code>, <code>desktop.ts</code></td></tr><tr><td><code>state</code></td><td>The main store, and the wait between two attempts of a request.</td><td><code>store.ts</code>, <code>retry.ts</code></td></tr><tr><td><code>strava</code></td><td>Connection to Strava and conversion of an activity to a track.</td><td><code>api.ts</code>, <code>track.ts</code></td></tr><tr><td><code>i18n</code></td><td>The texts in five languages, and the formats of numbers and dates.</td><td><code>index.ts</code>, <code>messages.ts</code>, <code>format.ts</code></td></tr><tr><td><code>ui</code></td><td>Panels, top bar, timeline, dialogs. <code>primitives/</code> holds the basic controls.</td><td><code>projectActions.ts</code>, <code>Timeline.tsx</code>, <code>SettingsPanel.tsx</code></td></tr></tbody></table>

Only `src/ui/primitives/` imports the component library, `@heroui/react`.

<a id="contracts"></a>
### The shared types: src/core/types.ts

Read this file first: its types are those the folders exchange. `Settings` (`src/state/store.ts`) and `Film` (`src/film/model.ts`) complete them.

<a id="coordinates"></a>
### Coordinates and units

A track is recorded in degrees (WGS84, the reference of GPS). The 3D scene works in metres, around an origin close to the track.

<a id="coord-svg"></a>
*From a recorded position to a pixel. Scroll the diagram sideways to see all of it.*

- **Local frame.** `createLocalFrame` (`src/geo/ellipsoid.ts`) builds it.
- **Origin.** `computeFrameOrigin` (`src/state/store.ts`) sets it when the first track arrives. Later tracks keep it.
- **Tiles.** `src/geo/mercator.ts` converts a position to a [tile](#genesis). Row `y = 0` is at the north.
- **Units.** Distances are in metres. A name states its unit: `atM` is in metres, `timeS` in seconds, `timeMs` in milliseconds.

**Rule**

Convert coordinates in TypeScript, never in a [shader](#three). Shaders compute with 32-bit floats, which lose the millimetres far from the origin.

Only the sky and the clouds use another frame. It is corrected by the geoid, the height of sea level over the GPS reference surface. `mslLocalToEcef` (`src/geo/geoid.ts`) computes it. Design notes: [Coordinate conventions](Architecture-overview#coordinate-conventions-see-srccoretypests).

<a id="data-flow"></a>
### From a track file to a film

<a id="flow-svg"></a>
*Solid arrows: the main path. Dashed: the data fetched in the background, and the project file. Scroll the diagram sideways to see all of it.*

1. `openFiles` (`src/ui/projectActions.ts`) receives the files, dropped or chosen.
2. `importFile` (`src/import/index.ts`) turns each one into tracks.
3. `useAppStore` holds the tracks, the origin of the local frame and the settings.
4. `buildFilmClock` (`src/film/clock.ts`) gives the state of the film at any time.
5. `computeFilmView` (`src/flyover/filmCamera.ts`) gives the camera for that state.
6. The scene draws the 3D image. `drawOverlay` (`src/overlay/compose.ts`) draws the 2D layer.
7. The export repeats steps 4 to 6 for each frame and sends the image to the video encoder.

**Rule**

Steps 4 to 6 compute an image from the film time and the settings, never from the previous image. The preview and the export then match. The one exception is the fade of the [labels](#d-scene).

<a id="domains"></a>
## Core domains, one by one

Each part covers one mechanism: its role, its data, the rule to keep and its files.

<a id="d-import"></a>
### Track and import

The app reads GPX, FIT, IGC, KML and KMZ files, up to 64 MB. `importFile` (`src/import/index.ts`) picks the parser from the file extension. `buildTrack` (`src/import/stats.ts`) then computes distance, ascent, time and bounds. A Strava activity or a route drawn on the map gives the same `Track` type.

`openFiles` (`src/ui/projectActions.ts`) receives every file and sends the tracks to `src/ui/importFlow.ts`. When points have no elevation, `completeImportedElevations` (`src/terrain/elevation.ts`) reads it from the relief. It gives up after 15 seconds.

The first track of an empty project also gets the automatic film « Standard ». `applyAutoFilm` (`src/ui/autoFilm.ts`) sets its duration, shots and stops. The film stays paused.

« Outils de la trace » offers nine tools, one file each in `src/import/tools/`:

- `trim.ts` and `cutSection.ts` remove the ends or a middle section.
- `removeSpikes.ts`, `removePauses.ts` and `simplify.ts` remove points.
- `reverse.ts` and `shiftTime.ts` change the direction and the time.
- `groundElevation.ts` takes the height of the relief.
- `splitStages.ts` (« Découper en étapes ») makes several tracks of one. `applyStageSplit` (`src/ui/applyTrackTool.ts`) puts them in the project, flown « À la suite ».

A tool can change the distance at which a point sits. `src/ui/applyTrackTool.ts` therefore calls `remapFilm` (`src/film/remap.ts`), which moves the stops and keyframes of the film.

**Rule**

A track tool returns the same array when it changes nothing. The app then records no undo step.

**Where to look**

- `src/import/gpx.ts` and `src/import/fit.ts`, the two main parsers.
- `src/import/chain.ts`, which orders several tracks one after the other.
- `src/ui/TrackTools.tsx`, the dialog of the tools.
- Design notes: [Track tools](Architecture-track#track-tools--outils-de-la-trace-), [Several tracks](Architecture-track#several-tracks--plusieurs-traces-), [Drawn route](Architecture-data#drawn-route).

**How to modify**

- For a new tool, follow [Add a track tool](#recipe-tool).
- For a new file format, write a parser, then add its extension to `SupportedExtension` and `importFile` in `src/import/index.ts`.
- Run `grep -rn igc src` to find the other places that list the formats: file dialog, messages, system file types.

<a id="d-terrain"></a>
### Terrain and imagery

The relief comes from [tiles](#genesis): elevation tiles hold the heights, imagery tiles the photo or map laid over them.

`createTerrainEngine` (`src/terrain/engine.ts`) starts from large tiles and splits those close to the camera into four, until the error on screen is under 3 pixels. A parent tile stays visible until its four children are ready, so the relief shows no hole.

Up to four [workers](#workers) turn the tiles into meshes. The page builds a tile itself when a worker fails or takes more than 30 seconds.

<a id="d-tiles"></a>
#### Sources, cache and offline packs

`src/terrain/sources.ts` lists the servers: `TERRAIN_SOURCES` for elevations and `IMAGERY_SOURCES` for photos and maps. Mapterhorn and the IGN photos are the defaults. `defaultImageryFor` picks another imagery source in some countries. `docs/sources.md` records the last check of each source.

`createTileFetcher` (`src/terrain/fetch.ts`) sends the requests:

- It keeps one queue per server, with 12 requests at once unless the source sets another number.
- It retries a failed tile three times, after 250 ms, 1 s and 4 s.
- It gives a server 8 seconds to answer and a whole request 30 seconds.

The browser keeps recent tiles in its own cache. The app stores tiles on the device for an offline pack, a set the user downloads for one area. `planOfflineTiles` lists the tiles, `offlinePolicy` applies the limits of each source, and `startPackDownload` fetches them. The tile fetcher reads the packs before the network.

<a id="d-imagery"></a>
#### Colours of the photos

« Couleurs de l’imagerie » changes the photos only, not the sky or the track. `src/terrain/imageryGrading.ts` holds the values, `src/terrain/imageryGradingShader.ts` applies them on the graphics card. The IGN photos lie under a grey veil: `imageryIgn`, in the second file, takes it off before the sliders.

**Rule**

Every tile request goes through a tile fetcher. A direct `fetch` ignores the limits, the packs and the retries.

**Where to look**

- `src/terrain/quadtree.ts`, the split of a tile into four.
- `src/terrain/tileJob.ts` and `src/terrain/tile.worker.ts`, the work of a worker.
- `src/core/deviceBudget.ts`, the limits for a phone, a tablet and a computer.
- `src/offline/policy.ts`, what each source allows offline.
- Design notes: [Terrain engine](Architecture-terrain#terrain-engine--design), [Offline packs](Architecture-data#offline-packs).

**How to modify**

- For a new source, read its terms of use, then follow [Add a data source](#recipe-source).
- To change the level of detail, start from `DEFAULT_ERROR_TARGET_PX` in `engine.ts`. A lower value loads more tiles.
- To correct the IGN photos again, change the numbers of `imageryIgn`. The method that gave them is in [Imagery colours](Architecture-atmosphere#imagery-colours--couleurs-de-limagerie-).

<a id="d-data"></a>
### Landmarks, boundaries and weather

The app asks public services for this data. Overpass answers queries on OpenStreetMap, the free world map, and Nominatim finds a place by its name. Open-Meteo gives the weather. The answers go into small stores, which the scene and the overlay read.

<a id="d-landmarks"></a>
#### Landmarks and the Overpass servers

`syncLandmarks` (`src/osm/store.ts`) asks for the summits, passes, villages, lakes and huts around the track. It cuts a long track into boxes of 40 km at most and keeps the answer for 30 days. `src/osm/landmarks.ts` then filters the list on the device, so a change of kind or of distance sends no request. `landmarkMode` gives the mode of a label: « Auto », « Toujours » or « Jamais ».

`OVERPASS_ENDPOINTS` names two servers. `runOverpassQuery` (`src/osm/overpass.ts`) moves from one to the other:

<table class="wide"><thead><tr><th>The server</th><th>What the app does</th></tr></thead><tbody><tr><td>Returns code 400</td><td>Stops, because the query is wrong. The server is not marked.</td></tr><tr><td>Fails in any other way</td><td>Asks the next server at once and marks this one for 5 minutes.</td></tr><tr><td>Is busy (codes 429, 502, 503, 504)</td><td>Does the same, then asks this one once more at the end, after the delay it gives, or 15 seconds.</td></tr><tr><td>Is the second of the list, and answers</td><td>Asks it first for one hour.</td></tr></tbody></table>

For 5 minutes, the next queries skip a server marked for a failure. They ask a server marked as busy last. When no other server is left, they ask them all.

**Rule**

Send every Overpass query through `overpass.ts`. It runs one request at a time, urgent ones first, because the public servers limit each client.

<a id="d-boundaries"></a>
#### Boundaries on the relief

« Limites sur le relief » draws countries, regions, departments, parks and protected areas. `src/osm/boundarySearch.ts` finds them by place or by name, or reads them from a file (GPX, KML or GeoJSON, a text format for map shapes). It keeps the part within 20 km of the track. `src/scene/BoundaryLayer.tsx` drapes each line: it gives every point the height of the ground below it. The label system shows its name.

`settings.boundaries` holds at most 8 boundaries, with their points. They are part of the project, so an export needs no search. Presets leave them alone.

<a id="d-weather"></a>
#### Weather, light and snow

`syncWeather` (`src/weather/store.ts`) asks Open-Meteo for the hours of the outing: past weather, or a forecast up to 16 days ahead. `sceneWeather.ts`, `sceneClouds.ts` and `snowLine.ts` turn it into haze, clouds and a snow line. `src/terrain/snowShader.ts` paints the snow on the relief, shaded by the sun.

The sun takes the recorded time of the point under the marker (`sunDateAt`, `src/flyover/sun.ts`). A track without times uses the hour chosen in the settings. `src/flyover/nights.ts` handles the nights of a trip of several days.

At night, `src/scene/villageLightPoints.ts` computes the lights of the villages from the landmarks already loaded, and `src/scene/VillageLights.tsx` draws them.

By day, far ranges fade into the colour of the sky behind them. `src/scene/cloudShaders.ts` adds this haze to the atmosphere (`patchAerosolHaze`). It has no setting.

« Ambiance », at the top of « Lumière », sets the sun, the sky, the snow and the colours in one click. Each look is a row of `LOOKS` (`src/scene/looks.ts`). It only writes existing settings.

**Rule**

A data service may fail without stopping the app. The film plays without its data, and the status bar offers « Réessayer ».

**Where to look**

- `src/osm/nominatim.ts` and `src/osm/region.ts`, the name and the outline of a place.
- `src/osm/water.ts`, `src/osm/forest.ts` and `src/osm/glacier.ts`, the areas drawn on the relief.
- `src/ui/BoundaryTab.tsx` and `src/ui/LandmarkPanel.tsx`, the panels.
- `src/scene/AtmosphereLayer.tsx` and `src/scene/CloudsLayer.tsx`, the sky and the clouds.
- Design notes: [OpenStreetMap landmarks](Architecture-data#openstreetmap-landmarks), [Boundaries](Architecture-data#boundaries), [Historical weather](Architecture-data#historical-weather), [Atmosphere](Architecture-atmosphere#atmosphere).

**How to modify**

- To add or replace an Overpass server, edit `OVERPASS_ENDPOINTS`, then add it to the CSP (see [Security model](#rust-security)).
- To make the distance clearer or hazier, change `AEROSOL_EXTINCTION` in `cloudShaders.ts`.
- For a new look, follow [Add a look or a colour harmony](#recipe-look).
- To add a kind of landmark, start from `OsmKind` in `overpass.ts`. The type check then lists the places to complete.

<a id="d-film"></a>
### The film and its clock

`settings.film` lists what happens, and the clock computes the state of the film at any time. The film has three parts: an opening shot, the flight along the track, and a closing shot. [Keyframes](#gl-project) set values along the track.

<table class="wide"><thead><tr><th>Element</th><th>Placed in</th><th>Effect</th></tr></thead><tbody><tr><td>Stop (<code>stops</code>)</td><td>Metres</td><td>The marker waits and the camera moves around it.</td></tr><tr><td>Speed section (<code>speeds</code>)</td><td>Metres</td><td>The flight goes faster or slower between two points.</td></tr><tr><td>Camera keyframe (<code>cameraKeys</code>)</td><td>Metres</td><td>Sets the framing at a point.</td></tr><tr><td>Keyframed setting (<code>paramKeys</code>)</td><td>Metres</td><td>Sets a value, such as the exposure, at a point.</td></tr><tr><td>Marker keyframe (<code>markerKeys</code>)</td><td>Metres</td><td>Changes the look of the marker.</td></tr><tr><td>Text, photo, video, sound (<code>texts</code>, <code>media</code>, <code>audio</code>)</td><td>Film seconds</td><td>Shows or plays during an interval.</td></tr></tbody></table>

`buildFilmClock` (`src/film/clock.ts`) joins these elements. Its `stateAt` returns the phase (`opening`, `flight`, `stop` or `closing`), the position on the track and the time inside the phase. `progressAtTime` and `timeAtProgress` convert between film time and position.

`src/film/timeline.ts` holds the edits: add, move, split, delete. Each one takes a film and returns a new film. The components call them through `editFilm` (`src/scene/usePacing.ts`), which records an undo step.

<a id="d-keys"></a>
#### Keyframes and interpolation

Interpolation is the way a value moves from one keyframe to the next. The field `ease` of the first of the two picks it, and `keyEase` (`src/flyover/cameraKeys.ts`) computes it.

<table class="wide"><thead><tr><th>Value of <code>ease</code></th><th>Movement</th></tr></thead><tbody><tr><td><code>douce</code>, the default</td><td>Starts and ends slowly.</td></tr><tr><td><code>reguliere</code></td><td>Constant speed, no pause at the keyframe.</td></tr><tr><td><code>depart-doux</code></td><td>Starts slowly.</td></tr><tr><td><code>arrivee-douce</code></td><td>Ends slowly.</td></tr><tr><td><code>fixe</code></td><td>Holds the value, then jumps at the next keyframe.</td></tr></tbody></table>

A marker keyframe has two transitions: a cross-fade by default, or « Coupe franche » (`cut: true`).

<a id="d-extract"></a>
#### Play area and extract

`src/film/workArea.ts` defines the play area, « Zone de lecture ». It is not saved with the project.

`filmExtent` (`src/export/schedule.ts`) turns it into the interval to export, and `buildFrameTimes` keeps the frames inside it. `filmSoundtrack` (`src/export/soundtrack.ts`) mixes the sound from the start of the film, then cuts it. « Un film par trace » ignores the play area.

<a id="d-opening"></a>
#### The start of the film

« Début du film » chooses the title card, « Horizon » (the title rises behind the mountains) or « Relief » (the IGN map becomes the relief). `src/flyover/openingStyle.ts` holds the moves. `src/scene/openingPlan.ts` finds the place of the title and prepares the map, once. `src/scene/OpeningScene.tsx` draws both. When one cannot be played (flat country, track outside France, map not loaded), the film starts on the card.

<a id="d-ending"></a>
#### The end of the film

« Fin du film » chooses the closing card or « Profil », where the line of the track leaves the relief and becomes the elevation profile. `src/flyover/profileEnding.ts` says when it plays and where each point of the line goes. `src/scene/ProfileLine.tsx` draws the line, and the overlay draws the title, the figures and the area under the profile. A track without elevation, or a closing shot under 3 seconds, ends on the card.

**Rule**

Anchor to metres what belongs to a place, and to seconds what belongs to the film. Adding a stop shifts every later time.

**Where to look**

- `src/film/model.ts`, the types of the film and their validation.
- `src/film/autoFilm.ts`, the three automatic films.
- `src/ui/Timeline.tsx` and `src/ui/timeline/`, the timeline on screen.
- Design notes: [Film and timeline](Architecture-film#film-and-timeline), [Automatic film](Architecture-film#automatic-film--film-automatique-).

**How to modify**

- For a new element, add its type and its check to `model.ts`, its effect to `clock.ts` and its edits to `timeline.ts`. Then draw it in `src/ui/timeline/`.
- To change the timing of « Horizon » or « Relief », start from the constants at the top of `openingStyle.ts`, in seconds of a 7-second opening. `LOWEST_CREST_DEG`, in `openingPlan.ts`, says how low a skyline may be for « Horizon ».
- To change the ending « Profil », start from the constants at the top of `profileEnding.ts`: its length, and `PROFILE_BACKDROP`, the share of its light the relief keeps behind the profile.
- For a new keyframed setting, follow [Add a keyframed setting](#recipe-key).

<a id="d-flyover"></a>
### Camera

`computeCameraView` (`src/flyover/camera.ts`) places the camera around the marker, in one of six styles: `chase`, `sway`, `orbit`, `top`, `cinematic`, `free`. `computeFilmView` (`src/flyover/filmCamera.ts`) adds the opening and closing shots, the stops, the camera keyframes and the fades between them. It also keeps the camera above the relief.

`src/film/model.ts` lists the choices offered to the user:

- `SHOT_STYLES`: the opening and closing shots.
- `STOP_CAMERAS`: the cameras of a stop. They are the camera of the film, orbit, wide, still, panorama, and view from the summit.

`filmViewAt` (`src/scene/filmView.ts`) reads the settings of the store and calls `computeFilmView`. The preview and the export both use it.

<a id="d-summit"></a>
#### View from the summit

The stop camera `sommet`, « Vue du sommet », is computed by `summitView` in `filmCamera.ts` (`SUMMIT_EYE_M`, `SUMMIT_MOVE_S`).

« Tour d’horizon » sets the part of the horizon it looks at: `turnDeg` degrees clockwise from the bearing `fromDeg`. `src/ui/SummitDial.tsx` draws the compass and `moveSweep` (`src/film/timeline.ts`) works out the angles. Its dots are the summits in sight: `summitsInSight` (`src/scene/labelModel.ts`) applies the rule of the 3D labels, and `src/scene/Labels.tsx` puts the result in `useSkylineStore`.

`syncSkylines` (`src/osm/skyline.ts`) finds the names of the summits up to 40 km away, from IGN and OpenStreetMap. It caches them for 30 days. The project does not store them, so an export without network may lack them.

**Rule**

Never compute the camera from its previous position. Otherwise the film changes with the frame rate.

**Where to look**

- `src/flyover/cameraSettings.ts`, the settings of the camera.
- `src/flyover/pacing.ts` and `src/flyover/flightSpeed.ts`, the speed along the track.
- `src/flyover/filmAudit.ts`, which replays a film and reports jolts and fast turns.
- Design notes: [Flyover](Architecture-flyover-camera#flyover), [View from the summit](Architecture-flyover-camera#view-from-the-summit--vue-du-sommet-).

**How to modify**

- For a new stop camera, add it to `STOP_CAMERAS`, give its path in `filmCamera.ts` and its label in `src/i18n/`.
- To change the compass, start from the constants at the top of `SummitDial.tsx`: its size, the number of dots and the angle between them. The smallest and largest sectors are `SUMMIT_TURN_RANGE` in `src/film/model.ts`.
- Run `npx vitest run src/flyover` after any change to the camera. The audit tests replay reference films.

<a id="d-scene"></a>
### 3D scene and labels

The scene is a tree of [react-three-fiber](#three) components. `FlyoverCanvas` creates the 3D view. `TerrainLayer` runs the terrain engine and gives the relief to its children: track, marker, water, snow, forests, glaciers, boundaries, labels, photos and sky.

`FlyoverRig` runs before each frame. It advances the film during playback and applies the camera.

The scene draws on demand. `wakeScene` (`src/scene/renderOnDemand.ts`) draws 30 frames after a change of the stores. Playback and loading tiles keep it drawing.

`Labels.tsx` draws the names: climbs, waypoints, landmarks, boundaries, summits. A source outside the scene publishes its list with `setLabelSource`. For each frame, `labelModel.ts` decides which ones show, from their distance and from the relief in front of them. `resolveOverlaps` gives a free place to the most important label. One already on screen keeps its place.

While the film runs, `stepPresence` fades each label in and out. It also keeps a label from blinking. On pause or after a jump, the current view alone decides.

**Rule**

Count in film seconds everything that a label remembers (`labelStepS`), never in real time or in frames. Otherwise the export differs from the preview. To cure a flicker, change the constants of « Stability in time » in `labelModel.ts`.

**Where to look**

- `src/scene/TrackLines.tsx`, `src/scene/trackLineSet.ts` and `src/scene/trackLineStyle.ts`, the lines of the track, their edging and their halo.
- `src/scene/markerSprite.ts` and `src/scene/markerBadge.ts`, the marker and its shadow.
- `src/scene/labelSources.ts`, the registry of label sources.
- `src/scene/PhotoPins.tsx`, the photos placed on the relief.
- Design notes: [On-demand rendering](Architecture-overview#on-demand-rendering), [Track and marker](Architecture-track#track-and-marker), [Labels](Architecture-data#openstreetmap-landmarks).

**How to modify**

- For a new layer, start from `BoundaryLayer.tsx` and mount it in `FlyoverCanvas.tsx`, inside `TerrainLayer`.
- If the layer reads a new store, subscribe to it in `renderOnDemand.ts`, or the view does not update.
- When React removes the component (it unmounts), call `dispose()` on what it created. This frees the memory of the graphics card.

<a id="d-overlay"></a>
### Overlay

The overlay is the 2D layer of the film. Its elements, such as the counters or the elevation profile, are widgets. `drawOverlay` (`src/overlay/compose.ts`) paints one frame on a [canvas](#canvas2d). The preview (`OverlayCanvas.tsx`) and the export (`exportOverlay.ts`) both call it.

`prepareOverlayFilm` (`src/overlay/data.ts`) computes once what does not change during the film. `overlayFilmFrameAt` gives the figures of one frame. A style from `themes.ts` sets the fonts and the colours. A widget sits at an anchor, such as a corner, or at a position set by hand. That position is a share of the frame without its margins.

Three choices are wider than one widget:

- **« Harmonie de couleurs »** colours the tracks, the marker, the labels and the overlay together. See `src/core/harmonies.ts` and `applyHarmony` (`src/project/harmony.ts`).
- **« Animation des textes »** sets how the texts come in and go out. `textMotion` (`src/overlay/draw.ts`) computes the movement.
- **« Bords de l’image »** exists for the style « Cinéma » only: black bars or a fade. `cinemaEdgesOf` gives the default: the fade in portrait, the bars otherwise.

**Rule**

Give sizes in units of 1% of the shorter side of the frame, never in pixels. Keep the credits of the map sources: their licences require them.

**Where to look**

- `src/overlay/settings.ts`, the settings and the anchors.
- `src/overlay/draw.ts`, the widgets.
- `src/overlay/structures.ts`, the styles that have a layout of their own.
- Design notes: [Film overlay](Architecture-film#film-overlay).

**How to modify**

- For a new widget, follow [Add a film widget](#recipe-widget).
- For a new harmony, follow [Add a look or a colour harmony](#recipe-look).

<a id="d-export"></a>
### Export pipeline

The export renders the film frame by frame, not in real time. `runExport` (`src/export/ExportController.tsx`) leads it, in this order:

<table class="wide"><thead><tr><th>Step</th><th>Function</th><th>What can go wrong</th></tr></thead><tbody><tr><td>1. Save the state of the preview</td><td><code>prepareRun</code></td><td>Nothing known.</td></tr><tr><td>2. Set the film size, before every render</td><td><code>createFrame<wbr>Driver</code></td><td>A window resize resets the size, so it is set each time.</td></tr><tr><td>3. Mix the sound, open the encoder</td><td><code>openEncoder</code></td><td>The browser refuses the codec, or a step takes too long.</td></tr><tr><td>4. Fetch the tiles ahead</td><td><code>startTile<wbr>Preload</code></td><td>A tile fails. Step 5 asks for it again.</td></tr><tr><td>5. For each frame, wait for its tiles</td><td><code>renderSettled<wbr>Frame</code></td><td>A tile is missing, or 5 minutes pass. The export stops and names the tile.</td></tr><tr><td>6. Add the overlay</td><td><code>composeFrame</code></td><td>The image is lost if an <code>await</code> separates steps 5 and 6.</td></tr><tr><td>7. Send the frame to the encoder</td><td><code>renderFilm</code></td><td>The graphics card resets. The frame is rendered again, twice at most.</td></tr><tr><td>8. Close the file</td><td><code>finishFilm</code></td><td>The encoder does not finish within 5 minutes.</td></tr><tr><td>9. Give the view back to the preview</td><td><code>restoreScene</code></td><td>It runs after an error too.</td></tr></tbody></table>

`renderFilm` is the loop that runs steps 5 to 7. `STEP_LIMIT_MS` holds the time limits of the other waits.

<a id="d-encoder"></a>
#### Encoders

`createExportEncoder` (`src/export/nativeEncoder.ts`) picks the encoder. `encoder.ts` uses [WebCodecs](#webcodecs). `nativeEncoder.ts` sends the images to ffmpeg, in the desktop app without WebCodecs (Linux). `sequenceEncoder.ts` writes PNG images. All three offer the same functions.

<a id="d-day"></a>
#### « Boucle » and « Journée entière »

Both show the light of a whole day, under a clear sky. « Boucle » is a clip of 12 seconds that repeats without a cut: `src/export/dayLoop.ts` gives the light and the camera at each moment, and `renderFilm` renders it like a film. « Journée entière » is a choice of the poster: the view is rendered at five hours, and `src/export/dayMix.ts` mixes the images from left to right. `src/export/dayView.ts` chooses where the camera stands, for both.

<a id="d-queue"></a>
#### Resume, series and queue

- **Resume.** The web export saves the encoded images on the device as it goes (`src/export/resume/`). After a crash or a closed tab, the app offers to continue within 3 days. Drafts, extracts, PNG images, ffmpeg exports, series and the queue have no resume. A « Boucle » can resume after an error, not after the app was closed.
- **Series.** `batch.ts` renders several formats, and `trackFilms.ts` renders one film per track.
- **Queue.** `queue.ts` stores each job with its whole project, so a later change does not alter it. On the desktop, the queue can run in its own window (`renderWindow.ts`).

**Rule**

Call `createWritableFile` in the click handler, before any `await`. A browser opens the file dialog only in answer to a click, and forgets the click after a pause.

**Where to look**

- `src/export/schedule.ts`, the frames, sizes and qualities.
- `src/export/capture.ts`, one finished frame.
- `src/export/soundtrack.ts`, the sound.
- `src/export/qualityTier.ts`, what « Standard », « Haute » and « Maximale » change.
- `src/ui/ExportPanel.tsx` and `src/ui/RenderQueue.tsx`, the panels.
- Design notes: [Video export](Architecture-export#video-export), [Render queue](Architecture-export#render-queue-and-rendering-in-the-background), [Resumable export](Architecture-desktop-mobile#resumable-export-exportresume).

**How to modify**

- To change the length of the loop, edit `LOOP_S` in `dayLoop.ts`. The heights and distances the camera may take are the constants of `dayView.ts`. The hours of the poster are in `fullDayHours` (`dayMix.ts`).
- For a new format, follow [Add an export format](#recipe-export).
- After a change to `renderFilm`, export a short film with « Brouillon rapide », then an extract. Then cancel an export.

<a id="d-project"></a>
### Project file and « Mes projets »

A project file (`.opnflvr`) holds the tracks, the settings and the media. `serializeProject` (`src/project/document.ts`) writes the document as [JSON](#languages). `encodeProjectFile` (`src/project/file.ts`) compresses it. `parseProject` reads it back, then `applyProject` (`src/project/apply.ts`) puts it into the store.

The document has a version number, `PROJECT_VERSION`, now 8. `MIGRATIONS` converts an older document one version at a time. `sanitizeSettings` replaces a missing or invalid setting with its default. A new setting with a default value therefore needs no new version.

<a id="d-library"></a>
#### « Mes projets »

`src/ui/library.ts` keeps the projects on the device, with earlier versions of each. It saves 3 seconds after the last change. The app starts on the home screen, with the latest projects.

- **One window per project.** `createProjectLocks` (`src/platform/projectLibrary.ts`) locks an open project for all the tabs (Web Locks). Without it, two tabs overwrite each other's changes.
- **« Enregistrer » writes the known file.** The library remembers the file of each project after a restart. `saveProject` writes to it, and `saveProjectAs` asks for a new place. Safari and Firefox download a copy instead.

**Rule**

A project saved by any earlier version opens and gives the same film. The files of `src/project/__fixtures__/` test it. Never regenerate or edit one.

**Where to look**

- `src/project/presets.ts`, the presets (saved sets of settings) and what they cover.
- Design notes: [Project format](Project-format), [Project](Architecture-data#project).

**How to modify**

- For a new setting, follow [Add a setting, end to end](#recipe-setting).
- To rename a setting or change its unit, raise `PROJECT_VERSION` and write the migration. Follow [Changing the format](Project-format#changing-the-format).

<a id="d-state"></a>
### Settings and undo

[State management](#state) explains the store and `setSetting`.

`src/project/history.ts` records the undo steps, 100 at most. Changes of the same setting less than 400 ms apart form one step. `beginGesture` groups a whole drag, and `transaction` groups several changes made by the code.

It covers the settings and the colours of the tracks. It leaves out the points of the tracks and the play area. A track tool and the closing of a project have their own « Annuler », in the message they show (`src/ui/applyTrackTool.ts`, `src/ui/projectActions.ts`).

Two signs show a change:

- **Unsaved changes**: the dot on the save button. `isProjectDirty` (`src/ui/shell.ts`) compares the project with `savedProject` in the store, by reference.
- **« Modifié »**: the ↺ button of a setting that differs from its default. `modifiedSettings` (`src/project/apply.ts`) compares the contents.

**Rule**

Never modify a settings object in place. React, the undo and the dot compare references, and miss the change.

**How to modify**

- For a control the user drags, call `beginGesture` at the press and the function it returns at the release.
- For a button that changes several settings, wrap the changes in `getSettingsHistory().transaction()`.

<a id="d-platform"></a>
### Platform: web and desktop

[The platform layer](#platform-abstraction) explains `getPlatform()` and its two implementations. Test that an optional member of `Platform` exists before you call it.

**Rule**

Use `getPlatform()` for files and storage. The exceptions are the few files that exist for the desktop alone.

**Where to look**

- `src/platform/platform.ts`, `src/platform/web.ts` and `src/platform/desktop.ts`.
- `src/platform/serviceWorker.js`, the script that keeps the website available without network.
- Design notes: [Desktop application](Architecture-desktop-mobile#desktop-application), [Web app and mobile](Architecture-desktop-mobile#installable-web-app-and-mobile).

**How to modify**

- For a new system feature, add an optional member to `Platform` and implement it where the system allows it.
- For a new server, add it to the CSP (see [Security model](#rust-security)).

<a id="d-i18n"></a>
### Translations

The interface exists in French, English, Spanish, Italian and German. Each language has a folder in `src/i18n/`, with one file per part of the app. French is the reference: its files define the type `Messages`. The TypeScript check fails when another language lacks a key.

`t` returns the text of a key. A component uses `useT()` instead, so that React redraws it when the language changes. `tRich` places components in a text. `src/i18n/format.ts` writes numbers and dates in the current language.

**Rule**

No visible text in the code of a component. Write the key in the five languages in the same commit.

**Where to look**

- `src/i18n/index.ts`, `t` and the current language.
- Design notes: [Internationalisation](Architecture-interface#internationalisation).

**How to modify**

- For a key or a language, follow [Add a translation key, or a language](#recipe-i18n).

<a id="d-errors"></a>
### Errors, time limits and retries

A wait without a limit freezes the app, so each wait has a maximum.

<table class="wide"><thead><tr><th>Wait</th><th>Limit</th><th>File</th></tr></thead><tbody><tr><td>Tile, first answer and whole request</td><td>8 s, 30 s</td><td><code>src/terrain/fetch.ts</code></td></tr><tr><td>Tile built by a worker</td><td>30 s</td><td><code>src/terrain/tileWorker.ts</code></td></tr><tr><td>Elevations at import</td><td>15 s</td><td><code>src/terrain/elevation.ts</code></td></tr><tr><td>Weather</td><td>30 s</td><td><code>src/weather/openMeteo.ts</code></td></tr><tr><td>Tiles of one exported frame</td><td>5 min</td><td><code>src/export/capture.ts</code></td></tr><tr><td>Other steps of the export</td><td>30 s to 5 min</td><td><code>src/export/ExportController.tsx</code></td></tr></tbody></table>

`src/state/retry.ts` repeats a failed data request after 10 s, 30 s, 1 min and 5 min. The status bar shows what failed. Before that, [Overpass servers](#d-landmarks) are asked in turn, and each failure except a code 400 marks the server for 5 minutes.

`ErrorBoundary` (`src/ui/ErrorBoundary.tsx`) surrounds the panels and the 3D view. A crash in one zone leaves the others working. `src/ui/errorToasts.ts` shows the errors that nothing else caught. `errorMessage` (`src/core/errors.ts`) turns any error into a text.

**Rule**

Tell the user what failed and what to do. Never leave a `catch` empty.

**Where to look**

- [Debugging and performance](#debug), for the symptoms and their causes.

**How to modify**

- For a new request, set a time limit with an `AbortSignal`, the object that cancels a request.

<a id="day-to-day"></a>
## Day-to-day: install, run, test, release, debug

<a id="install"></a>
### Install the prerequisites

<table class="wide"><thead><tr><th>You need</th><th>For</th><th>How</th></tr></thead><tbody><tr><td><strong>Git</strong></td><td>the history of the code</td><td>From git-scm.com. Then run <code>git config --global user.name "…"</code> and <code>git config --global user.email "…"</code> once.</td></tr><tr><td>A GitHub account with write access to the repository</td><td>pull requests, releases, the website</td><td>The owner of the repository gives the access in its <em>Settings</em>.</td></tr><tr><td><strong><code>gh</code></strong></td><td>GitHub from the terminal</td><td>From cli.github.com. Run <code>gh auth login</code> once: Git can then push too.</td></tr><tr><td><strong>Node 24</strong> (npm comes with it)</td><td>everything</td><td>From nodejs.org. Or with a version manager: <code>nvm install 24</code> then <code>nvm use 24</code> on Linux, macOS and WSL. On Windows, <code>fnm install 24</code> then <code>fnm use 24</code>.</td></tr><tr><td>A code editor</td><td>reading and changing the code</td><td>Any editor that shows TypeScript errors. The repository imposes none.</td></tr><tr><td>Chrome or Edge</td><td>running and debugging the app</td><td>Without a graphics card the 3D view works, slowly.</td></tr><tr><td><strong>Rust 1.95</strong> or later</td><td>the desktop app only</td><td>From rustup.rs, plus the system libraries of <a href="Deploying#prerequisites">docs/deploying.md</a>.</td></tr><tr><td><code>ffmpeg</code></td><td>video export in the Linux desktop app</td><td><code>sudo apt install ffmpeg</code></td></tr><tr><td><code>curl</code></td><td>testing a map server from the terminal</td><td>Already on Windows, macOS and most Linux systems. Otherwise <code>sudo apt install curl</code>.</td></tr></tbody></table>

On Windows, use one of two terminals: PowerShell, or WSL. WSL is a Linux system inside Windows, installed with `wsl --install`. The commands below suit both, except where a PowerShell form is given.

The [build chain](#npm-vite) explains npm, the lock file and the development server.

*terminal*

```
git clone https://github.com/OpenFlyOver/openflyover.git
cd openflyover
node --version      # v24 or later
npm ci              # installs the packages
npm run dev         # prints http://127.0.0.1:5173/ ; stop it with Ctrl+C
```

Open the address in Chrome and click « Essayer avec l'exemple ». A sample hike loads and the film can play.

Run `npm ci` again after each `git pull` that changes `package-lock.json`.

<a id="commands"></a>
### The commands

`npm run <name>` runs a script: a command that `package.json` records under a short name. `npx <tool>` runs a tool installed in `node_modules/`.

<table class="wide"><thead><tr><th>Command</th><th>What it catches or produces</th></tr></thead><tbody><tr><td><code>npm run typecheck</code></td><td>Type errors, missing translations, forgotten entries in a table of ids. Prints two header lines and nothing else when all is well.</td></tr><tr><td><code>npm run lint</code></td><td>Risky code, misused React hooks, and imports that break the <a href="#module-map">module layers</a> (<code>.oxlintrc.json</code>). Only lines marked <code>error</code> fail.</td></tr><tr><td><code>npm run format</code></td><td>Nothing: it rewrites the layout of <code>src</code>, <code>e2e</code> and <code>scripts</code>. CI runs <code>npm run format:check</code>, which fails on an unformatted file.</td></tr><tr><td><code>npx vitest run --maxWorkers=1</code></td><td>Wrong behaviour of functions and panels. <code>npm test</code> runs the same tests on several cores.</td></tr><tr><td><code>npm run check:architecture</code></td><td>A path cited in <code>ARCHITECTURE.md</code> or <code>docs/architecture/</code> that no longer exists.</td></tr><tr><td><code>node scripts/check-user-guides.mjs</code></td><td>A section, anchor or picture present in one user guide and missing in the other language.</td></tr><tr><td><code>npm run build</code></td><td>Type errors in <code>vite.config.ts</code> too, and bundling errors. Writes the website to <code>dist/</code>.</td></tr><tr><td><code>node scripts/check-bundle-size.mjs</code></td><td>A first screen over its budget (615 kB compressed). Run it after a build.</td></tr><tr><td><code>npm run preview</code></td><td>Serves <code>dist/</code> on http://localhost:4173. Use it when a fault shows only on the published website.</td></tr><tr><td><code>npm run e2e</code></td><td>A broken path through the real app. See <a href="#e2e">End-to-end tests</a>.</td></tr><tr><td><code>npm run tauri:dev</code></td><td>Opens the desktop app on the development server.</td></tr><tr><td><code>npm run tauri:build</code></td><td>Builds the desktop app and the installers of your system, in <code>src-tauri/target/release/bundle/</code>.</td></tr><tr><td><code>npm run notices</code></td><td>Rewrites the third-party licence files. Needed after a dependency change.</td></tr></tbody></table>

<a id="before-push"></a>
#### Before each push

Run the checks that a pull request must pass:

*terminal*

```
npm run format                        # lays out your files first
npm run lint
npm run format:check
node scripts/check-user-guides.mjs
npm run check:architecture
npm test
npm run build                         # also checks the types
node scripts/check-bundle-size.mjs    # reads the result of the build
```

If you changed `src-tauri/`, also run `cargo test --locked` in that folder, after the build. On a small machine, replace `npm test` with `npx vitest run --maxWorkers=1`.

#### Read a type error

This output comes from a setting `demoFlag` added to `src/state/store.ts` only:

*npm run typecheck, shortened*

```
src/scene/TerrainLayer.test.tsx(182,47): error TS2741: Property 'demoFlag' is missing
  in type '{ terrainSourceId: string; … }' but required in type 'Settings'.
```

1. Read the place: the file, then the line and the column, here 182 and 47.
2. Read the message from its end. The type `Settings` requires a field, and the object at line 182 lacks it.
3. Correct the first error, then run the command again: one mistake often gives several errors.

<a id="unit-tests"></a>
### Unit tests (Vitest)

A unit test calls one function or one panel and compares the result with the expected one. Vitest runs them. A test file sits beside the code it tests: `camera.ts` and `camera.test.ts`. The tests run in Node, without a browser. The files that need a page start with `// @vitest-environment jsdom`, which simulates one.

*terminal*

```
npx vitest run src/state/store.test.ts        # one file
npx vitest run src/i18n                       # one folder
npx vitest run src/state -t "setSetting"      # the tests whose name contains the text
npx vitest src/state/store.test.ts            # runs again at each save; q quits
```

#### Read a failing test

This output comes from a setting added to `src/state/store.ts` but not to the test:

*output, shortened*

```
 FAIL  src/state/store.test.ts > settings and misc > setSetting updates one key and keeps the others
- Expected
+ Received
+   "demoFlag": false,

 ❯ src/state/store.test.ts:189:45
    189|     expect(useAppStore.getState().settings).toEqual({

      Tests  1 failed | 23 passed (24)
```

1. Read the `FAIL` line: the file, the group of tests, the test.
2. Read the difference. `-` marks what the test expects, `+` what the code returned.
3. Open the file at the line after `❯`: here line 189, column 45.
4. Decide which side is wrong. If you changed the behaviour on purpose, change the test. Otherwise fix the code.

The texts that tests compare are in French, the default language.

<a id="e2e"></a>
### End-to-end tests

An end-to-end test uses the whole app in a real browser, as a user does. `npm run e2e` starts its own development server, opens a hidden Chromium and clicks through the app. The scenarios of `e2e/run.mjs` run in order in the same page. A scenario fails on a wrong result, or on an unexpected error in the browser console.

Environment variables are values given to a program when it starts. The script reads these:

<table class="wide"><thead><tr><th>Variable</th><th>Effect</th></tr></thead><tbody><tr><td><code>OPENFLYOVER_CHROME</code></td><td>Path of the browser to use. Any Chrome works.</td></tr><tr><td><code>OPENFLYOVER_E2E_ONLY=export,projet</code></td><td>Runs these scenarios only. The names are the <code>id</code> fields in the file.</td></tr><tr><td><code>OPENFLYOVER_E2E_SKIP_EXPORT=1</code></td><td>Skips the real video export, the slowest part.</td></tr><tr><td><code>OPENFLYOVER_E2E_GPU=1</code></td><td>Uses the graphics card. Without it the processor draws the 3D view.</td></tr></tbody></table>

Without `OPENFLYOVER_CHROME`, the script looks for a browser at one Linux path only. Elsewhere it stops with « Chromium introuvable ». The usual paths of Chrome are:

- Windows: `C:\Program Files\Google\Chrome\Application\chrome.exe`
- macOS: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`
- Linux: `/usr/bin/google-chrome`

On Linux and macOS, put the variable before the command: `OPENFLYOVER_E2E_ONLY=export npm run e2e`. In PowerShell, set it first: `$env:OPENFLYOVER_E2E_ONLY = 'export'`. Put quotes around a path that contains a space.

Each scenario prints `✓` or `✗` with its title. The last line names the folder that holds a screenshot of each failure.

`npm run e2e:webkit` does a shorter run in WebKit, the engine of Safari. Run `npx playwright install webkit` once before it.

<a id="manual-checks"></a>
### Manual checks on a real machine

No automatic test judges the picture, the sound or the speed. Check by hand a change to the interface, the 3D view or the export.

- **Before the merge**, check the area you changed on a computer with a graphics card. Keep the browser console open: no red error is expected. For the layout of a phone, press <kbd>F12</kbd> in Chrome, then Ctrl+Shift+M.
- **After the merge**, wait for the « Website » workflow. Then check https://openflyover.github.io/openflyover/ on an iPhone with Safari and an Android phone with Chrome. If a step fails, [undo the deployment](#undo-deployment).

The repository gives no way to open an unmerged branch on a phone. `npm run dev` answers on your computer only, and [import and export need HTTPS](Deploying#https-required).

<table class="wide"><thead><tr><th>Area</th><th>Check</th></tr></thead><tbody><tr><td>Phone: start</td><td>In a private tab, tap « Essayer avec l'exemple ». The photos of the ground appear within seconds and the film plays.</td></tr><tr><td>Phone: layout</td><td>Open each tab of the bottom bar. Drag the sheet up and down. Turn the phone to landscape and back: nothing is cut off.</td></tr><tr><td>Phone: timeline</td><td>Add a text on the timeline and move it with a finger.</td></tr><tr><td>Phone: export</td><td>Export a 5 s film at 720p. Export again and put the tab in the background for ten seconds. The export continues, or says why it stopped.</td></tr><tr><td>Computer: export</td><td>Export a 60 s film in 1080p, then one in 9:16. Both have the right duration and the sound in sync. A cancelled export leaves no file.</td></tr><tr><td>Computer: terrain</td><td>Play a low flight over mountains frame by frame in the exported file: no hole, no grey tile, no frame less sharp than its neighbours.</td></tr><tr><td>Computer: network</td><td>Cut the network: the status bar names the failed layers. Restore it: they load again by themselves.</td></tr><tr><td>Desktop app</td><td>Install the file made by <code>npm run tauri:build</code>. The map loads, the save dialog opens, a video is written. On Linux, also try without <code>ffmpeg</code>: the export panel says so.</td></tr><tr><td>Updates</td><td>With an older version installed, « À propos et mises à jour » › « Rechercher une mise à jour » finds the new one. « Installer et redémarrer » installs it.</td></tr></tbody></table>

<a id="ci"></a>
### Continuous integration

Continuous integration (CI) runs the checks on GitHub at each change. Each file of `.github/workflows/` is a workflow: a list of jobs and the event that starts them. The results are in the *Actions* tab and at the bottom of each pull request. To read a failure, click its red cross, then the red step.

<table class="wide"><thead><tr><th>Workflow</th><th>When</th><th>What it does</th></tr></thead><tbody><tr><td><code>ci.yml</code> « CI »</td><td>each pull request, each push to <code>master</code></td><td>Jobs <code>lint</code> (also format, file names, cited paths, user guides), <code>test</code>, <code>build</code> (also the size budget) and <code>webkit</code>. <code>types-os</code> builds the types on Windows. <code>rust</code> runs <code>cargo test</code> when <code>src-tauri/</code> changed.</td></tr><tr><td><code>e2e.yml</code> « E2E »</td><td>each pull request, by hand</td><td>The e2e suite. The video export runs only for a <code>release/</code> branch or a manual run. The screenshots of a failure are attached to the run.</td></tr><tr><td><code>security.yml</code> « Security »</td><td>each pull request, each push to <code>master</code>, weekly</td><td>Code scan, known flaws in the Rust crates, flaws and licences of new dependencies.</td></tr><tr><td><code>pages.yml</code> « Website »</td><td>each push to <code>master</code></td><td>Tests, builds and publishes the website.</td></tr><tr><td><code>release-pr.yml</code> « Release pull request »</td><td>push to <code>master</code> that changes a lock file</td><td>Prepares the next patch version when a dependency shipped with the app changed.</td></tr><tr><td><code>release-tag.yml</code> « Release tag »</td><td>merge of a <code>release/</code> branch</td><td>Creates the tag <code>vX.Y.Z</code> and starts the next workflow.</td></tr><tr><td><code>desktop.yml</code> « Desktop installers »</td><td>a <code>v</code> tag, by hand</td><td>Builds the installers. With a tag, creates the GitHub release.</td></tr><tr><td><code>dependabot.yml</code> « Dependabot auto-merge »</td><td>pull requests of Dependabot</td><td>Merges the small updates once the required checks pass.</td></tr><tr><td><code>links.yml</code> « Links »</td><td>weekly</td><td>Reports dead links in the documentation.</td></tr><tr><td><code>wiki.yml</code> « Wiki »</td><td>push to <code>master</code> that changes the docs</td><td>Copies the documentation to the GitHub wiki. Never edit the wiki by hand.</td></tr></tbody></table>

**Required before a merge:** `lint`, `test`, `build` and `rust`. This rule is a GitHub setting, not a file: read it in *Settings* › *Rules* or *Settings* › *Branches*. Read the other checks too, above all `webkit` and the e2e suite. They depend on public map servers and can fail without a fault in the code.

<a id="ci-fails"></a>
#### When a check fails

Run the same command on your computer, correct, commit and push. If the log shows a network error, click *Re-run failed jobs* instead.

<table class="wide"><thead><tr><th>Red job</th><th>What to do</th></tr></thead><tbody><tr><td><code>lint</code></td><td>Read which step is red. For <code>format:check</code>, run <code>npm run format</code>. For the others, see <a href="#before-push">Before each push</a>.</td></tr><tr><td><code>test</code></td><td>Run the file named after <code>FAIL</code> with <code>npx vitest run &lt;file&gt;</code>.</td></tr><tr><td><code>build</code></td><td>A type error, or a first screen over its budget. For the budget, load the new code with <code>import()</code> (<a href="#npm-vite">chunks</a>).</td></tr><tr><td><code>types-os</code> alone</td><td>Often two names that differ only by capitals, such as <code>VillageLights.tsx</code> and <code>villageLights.ts</code>. Windows confuses them. Rename one with <code>git mv</code>. <code>lint</code> finds only the pairs with the same extension.</td></tr><tr><td><code>rust</code></td><td>Run <code>cargo test --locked</code> in <code>src-tauri/</code>.</td></tr><tr><td><code>webkit</code>, <code>e2e</code></td><td>Run the job again once. If the same scenario fails, look at the screenshots of the e2e run, then run that scenario alone (<a href="#e2e">End-to-end tests</a>).</td></tr></tbody></table>

<a id="release"></a>
### Release procedure

The website follows `master`. A release adds a version number, a tag and the desktop installers. [docs/installers.md](Installers#building-the-installers) is the reference.

A version number has three parts, X.Y.Z. A new patch version (Z) only corrects. A new minor version (Y) adds functions. A new major version (X) can break what worked before. The example below releases 1.9.0.

1. **Start from an up-to-date `master` whose checks are green.**

   *terminal*

   ```
   git switch master
   git pull
   npm ci
   git switch -c release/1.9.0
   ```

   The name must be `release/X.Y.Z`. With another name, no tag is created.
2. **Put the new number in the five files.** `npm version 1.9.0 --no-git-tag-version` changes `package.json` and `package-lock.json`. Edit the other three by hand: `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, and the `openflyover` entry of `src-tauri/Cargo.lock`.

   No check compares the five files. List the places that hold the new number:

   *terminal*

   ```
   git grep -n "1\.8\.0" -- package.json package-lock.json src-tauri/tauri.conf.json src-tauri/Cargo.toml src-tauri/Cargo.lock
   ```

   Each of the five files must appear, `package-lock.json` twice at its top. Other lines are packages that have the same number. Then run `cargo tree --locked` in `src-tauri/`. It fails if `Cargo.lock` and `Cargo.toml` disagree. Without Rust, the `rust` job of the pull request finds the same fault.
3. **Name the version in `CHANGELOG.md`.** Rename `## Unreleased` to `## 1.9.0 (March 2027)`, with the current month.
4. **Write the « Nouveautés » entry**, the window that presents a new version inside the app. Add a block at the top of `WHATS_NEW` in `src/ui/whatsNew.ts`, copied from the previous one. Set its `version` to `'1.9'`.

   Name the texts after the version without its dot: `v19.<topic>.title` and `v19.<topic>.text`. Write them in the five `src/i18n/<lang>/news.ts`. The block reads them as `t('news.v19.<topic>.title')`.

   Nothing reminds you of this step. Skip it for a version with corrections only.

   Verify: `npm run typecheck`, then `npx vitest run src/ui/WhatsNewDialog.test.tsx`.
5. **Run `npm run notices`** if a dependency changed since the last release. Commit `THIRD_PARTY_NOTICES.md`, `src-tauri/installer/license.rtf` and `src-tauri/installer/license.txt`.
6. **Do the [manual checks](#manual-checks)** of what changed. For a minor version, also measure the reference projects of [docs/benchmark.md](Benchmark).
7. **Push and open the pull request.**

   *terminal*

   ```
   git status                                # lists the changed files: only those of the steps above
   git add -A                                # selects them all for the commit
   git commit -m "chore(release): 1.9.0"
   git push -u origin release/1.9.0
   gh pr create --title "chore(release): 1.9.0" --body "Release 1.9.0"
   ```

   The e2e suite exports a real video on this branch. Wait for it.
8. **Merge the pull request.** « Release tag » creates `v1.9.0`. « Desktop installers » then creates a draft release and builds.
9. **Wait 15 to 30 minutes, then open the *Releases* page.** The workflow publishes the release once it holds an `.exe` file (Windows) and an `.AppImage` file (Linux). It does not wait for macOS.

   If the Windows or Linux build fails, the release stays a draft. Open the run and click *Re-run failed jobs*. The macOS job, run again, adds its file to the release already published.

   Verify: the release holds the `.exe`, `.msi`, `.AppImage`, `.deb` and `.dmg` files. With the update key set, it also holds `.sig` files and `latest.json`.

If no tag appears, [docs/installers.md](Installers#building-the-installers) gives the two commands that create it.

#### Dependency updates

Dependabot is a GitHub service that watches for new versions of the packages. It opens pull requests: npm and Rust packages every week, workflow actions every month.

- **Small updates** (minor and patch) merge by themselves when the required checks pass.
- **Major versions and the `rendering` group** wait for you. The group holds three.js, the libraries around it and mediabunny. Check them as below, then merge.
- **The patch release** follows. When a shipped package changed, « Release pull request » opens or updates a `release/X.Y.Z` pull request. Its version, changelog and licences are ready. It releases everything on `master`: with new functions there, make a minor version by hand instead. Its checks do not start by themselves: close and reopen the pull request to start them, then merge.

« Release pull request » needs a setting of the repository: *Settings* › *Actions* › *General* › *Allow GitHub Actions to create and approve pull requests*.

To check an update that waits for you:

1. Run `gh workflow run e2e.yml --ref <branch>`. This run exports a video, but keeps no copy for you to watch.
2. Run `gh pr checkout <number>`, then `npm ci` and `npm run dev`.
3. Export a film with the sample hike and watch it.
4. Return to your work with `git switch master`, then `npm ci`.

<a id="undo-deployment"></a>
### Undo a bad deployment

#### The website

Each merge publishes the website. To go back, make a commit that cancels the faulty merge. First find it:

*terminal*

```
git switch master
git pull
git log --oneline --first-parent -10    # one line per merge, the last one first
```

Each line starts with the code of a commit, here `1a2b3c4`. The text after it tells how the pull request was merged. `--first-parent` hides the commits of the branches: cancelling only one of them can leave half a change.

*terminal*

```
git switch -c fix/undo-1a2b3c4
git revert -m 1 1a2b3c4     # if the text starts with « Merge pull request »
git revert 1a2b3c4          # in the other case (a squashed pull request)
git push -u origin fix/undo-1a2b3c4
gh pr create --title "fix: undo 1a2b3c4" --body "Cancels 1a2b3c4, which broke the website."
```

Run one of the two `git revert` commands only. It opens an editor for the message: save and close it. Then:

1. Merge the pull request when its required checks are green.
2. Open *Actions* › « Website » and wait until the run is green.
3. Reload the site and check that the fault is gone.

#### A desktop release

An installed app looks for updates only when the user asks. It reads the latest published release and ignores drafts and pre-releases.

1. Open the release on GitHub, click *Edit*, tick *Set as a pre-release* and save. The app no longer offers it.
2. Correct the fault on `master`.
3. Release the next patch version, for example 1.9.1, with the procedure above. It reaches the copies already on the faulty version.

<a id="secrets"></a>
### Accounts and secrets

A secret is a value that GitHub gives to a workflow and never shows again. The secrets are in *Settings* › *Secrets and variables* › *Actions*. `gh secret list` prints their names. Never write a value in a file of the repository.

<table class="wide"><thead><tr><th>Secret</th><th>Used by <code>desktop.yml</code> to</th></tr></thead><tbody><tr><td><code>TAURI_SIGNING_PRIVATE_KEY</code>, <code>TAURI_SIGNING_PRIVATE_KEY_PASSWORD</code></td><td>Sign the updates of the desktop app.</td></tr><tr><td><code>WINDOWS_CERTIFICATE</code>, <code>WINDOWS_CERTIFICATE_PASSWORD</code></td><td>Sign the Windows installers.</td></tr><tr><td><code>APPLE_CERTIFICATE</code>, <code>APPLE_CERTIFICATE_PASSWORD</code>, <code>APPLE_SIGNING_IDENTITY</code></td><td>Sign the macOS app.</td></tr><tr><td><code>APPLE_ID</code>, <code>APPLE_PASSWORD</code>, <code>APPLE_TEAM_ID</code></td><td>Have the macOS app notarised: a check that removes the warning at the first launch.</td></tr></tbody></table>

[docs/installers.md](Installers#automatic-updates-maintainer-setup) says that the update key is set, without a password. This is right only if the key was made with an empty one. It also says that the installers carry no certificate yet, and how to add one.

Never lose the file of the private update key: installed apps accept only updates signed with it. Keep a backup outside GitHub. The repository does not say where the current file is.

<a id="maintenance"></a>
### Maintenance calendar

<table class="wide"><thead><tr><th>When</th><th>What to look at</th></tr></thead><tbody><tr><td>Each week</td><td>The Dependabot pull requests that did not merge. The Monday runs of « Security » and « Links » in the <em>Actions</em> tab. The new issues.</td></tr><tr><td>Each month</td><td>The Dependabot pull request for the workflow actions. The <code>release/X.Y.Z</code> pull request, if one is open. The published site: open the sample and export a short film.</td></tr><tr><td>Each year</td><td>The terms and addresses of the sources in <a href="Data-sources">docs/sources.md</a>, which gives the date of the checks. The version of Node. The expiry date of the certificates, once you have some.</td></tr></tbody></table>

<a id="security-alerts"></a>
### Security alerts

Open the *Security* tab of the repository, then *Code scanning*. It lists the risky patterns found by CodeQL, the code scanner of GitHub, with the file and the line. Correct the code. Dismiss a false alert there, with a reason.

Such a finding does not turn the `codeql` job red. Whether it blocks a merge depends on the settings of GitHub, which the repository does not record. A red job of the « Security » workflow means something else:

<table class="wide"><thead><tr><th>Red job</th><th>Meaning</th><th>What to do</th></tr></thead><tbody><tr><td><code>codeql</code></td><td>The analysis itself failed.</td><td>Read the log of the red step. Run the job again.</td></tr><tr><td><code>cargo-audit</code></td><td>A Rust package has a published flaw. The log names it.</td><td>Follow the steps below.</td></tr><tr><td><code>dependency-review</code></td><td>A pull request adds a package with a serious flaw or a refused licence.</td><td>Choose another version or another package. Do not merge.</td></tr></tbody></table>

To correct a Rust package:

1. On a new branch, run `cargo update -p <crate>` in `src-tauri/`. Then run the checks of [Before each push](#before-push), with `cargo test --locked`.
2. Open a pull request and merge it.
3. If the package is compiled into the app, « Release pull request » opens the next patch version. Start its checks as in [Dependency updates](#release), then merge it.

If no correction exists, add an exception to `src-tauri/.cargo/audit.toml`, with its reason.

People report a flaw in private, with *Security* › *Report a vulnerability*. [SECURITY.md](Security) promises an answer within a week. Only the latest release gets corrections.

<a id="debug"></a>
### Debugging and performance

The browser dev tools are a panel of Chrome that shows what the page does. Press <kbd>F12</kbd> on the page, with `npm run dev` running.

<table class="wide"><thead><tr><th>Tab</th><th>Use</th></tr></thead><tbody><tr><td><em>Console</em></td><td>Errors in red, with the call stack: the list of functions that led to the error. Click the file name to open the line. <code>console.log(value)</code> in the code prints here. The lines starting with <code>[export]</code> give the timings of an export.</td></tr><tr><td><em>Sources</em></td><td>The source files, readable as in the editor, and the debugger. Press Ctrl+P, type <code>store.ts</code>, click a line number: the code stops there (breakpoint). F8 continues, F10 steps over, F11 steps into.</td></tr><tr><td><em>Network</em></td><td>Every request: map tiles, weather, OpenStreetMap. Red lines failed. « Disable cache » and the throttling list reproduce a first visit on a slow network.</td></tr><tr><td><em>Application</em></td><td>What the browser stores: preferences in <em>Local storage</em> (keys <code>openflyover.*</code>), tiles and projects in <em>Cache storage</em>. <em>Clear site data</em> gives a fresh profile and deletes « Mes projets ».</td></tr><tr><td><em>Performance</em></td><td>Records where the time goes, function by function.</td></tr></tbody></table>

Two behaviours to know before you debug:

- A log can appear twice: in development, [React runs each effect twice](#react) at the start.
- The 3D view draws only when something changes. A breakpoint in `useFrame` may not be reached until you move the camera.

The app has its own report: « Réglages » › « Diagnostic » › « Afficher le rapport ». « Export de test sans encodage », in the same place, tells a slow render from a slow encoder.

<table class="wide"><thead><tr><th>Symptom</th><th>Where to look</th></tr></thead><tbody><tr><td>White or missing ground</td><td><em>Network</em>: a tile that fails or comes back white. Try another imagery source.</td></tr><tr><td>A setting changes nothing in the 3D view</td><td>Read the setting inside <a href="#three"><code>useFrame</code></a>, the function that runs before each drawn image. If the change comes from outside the stores, call <code>wakeScene()</code> (<code>src/scene/renderOnDemand.ts</code>).</td></tr><tr><td>« Failed to fetch »</td><td>The server is down, or refuses requests from a web page (<a href="#runtime">CORS</a>), or its address is missing from the <a href="#rust-security">CSP</a>.</td></tr><tr><td>Works in the browser, fails in the desktop app</td><td>The CSP in <code>src-tauri/tauri.conf.json</code>, or a missing permission in <code>src-tauri/capabilities/default.json</code>.</td></tr><tr><td>An export stops</td><td>The message, the <code>[export]</code> lines, the diagnostic report. On a phone, the system closes a tab that uses too much memory.</td></tr><tr><td>The camera jumps</td><td>Run <code>auditFilmCamera</code> (<code>src/flyover/filmAudit.ts</code>) from a test. It lists each jump with its time. Copy a case of <code>src/flyover/filmAudit.test.ts</code>.</td></tr></tbody></table>

For the desktop app, run `npm run tauri:dev`. Right-click in the window and choose *Inspect* to open the same tools. They exist in this development build only, not in an installed app. The output of the Rust code is in the terminal.

<a id="issue-to-pr"></a>
### From an issue to a pull request

An issue is a numbered note on GitHub that describes a bug or a wish. [Git and GitHub](#git) explains the pull request.

1. **Create a branch** from an up-to-date `master`: `git switch -c fix/42-short-name`. Features use `feat/`, documentation `docs/`.
2. **Reproduce the problem** and note the exact steps. Play the film twice: a fault seen only the first time comes from tiles still loading.
3. **Find the code.** Search the French label in `src/i18n/fr/` to get its key. Search the key in `src/ui/` to get the component, then follow the setting or the function it uses. The [repository tour](#repo-tour) names the file to open first in each folder.
4. **Write a test that fails**, then correct the code until it passes.
5. **Update the documents.** Add a line under `## Unreleased` in `CHANGELOG.md` if users see the change. Correct the page of `docs/architecture/` that describes what you changed.
6. **Run the checks** of [Before each push](#before-push), then commit and push as in the [guided change](#first-change).
7. **Open the pull request** with `gh pr create --web`. The page opens in the browser with the template of the project: fill in each part. `Fixes #42` in the description closes the issue at the merge.

<a id="git-recovery"></a>
### Recover with Git

Run `git status` first. It names your branch, the changed files and any operation in progress.

#### Update a branch from master

*terminal*

```
git fetch origin                      # downloads the new commits, changes no file
git merge origin/master               # adds them to your branch
npm ci                                # if package-lock.json changed
```

#### Resolve a conflict

A conflict means that your branch and `master` changed the same lines. Git stops the merge and marks the lines in the file:

*a file in conflict*

```
<<<<<<< HEAD
your version
=======
the version of master
>>>>>>> origin/master
```

1. Run `git status` and open each file listed as *both modified*.
2. Keep the right lines, from one side or both. Delete the three marker lines.
3. For `package-lock.json`, edit nothing by hand. Run `git checkout --theirs package-lock.json`, then `npm install`.
4. Run the checks of [Before each push](#before-push).
5. Run `git add <files>`, then `git status`. Expect `All conflicts fixed but you are still merging`.
6. Run `git commit`. An editor opens with a ready message: save and close it.

To return to the state before the merge, run `git merge --abort`.

#### Discard a change

<table class="wide"><thead><tr><th>You want to</th><th>Command</th></tr></thead><tbody><tr><td>lose the changes of a file since the last commit</td><td><code>git restore &lt;file&gt;</code>. They cannot be recovered.</td></tr><tr><td>take a file out of the next commit</td><td><code>git restore --staged &lt;file&gt;</code></td></tr><tr><td>undo the last commit, not yet pushed, and keep its changes</td><td><code>git reset --soft HEAD~1</code>. <code>HEAD~1</code> is the commit before the last one.</td></tr><tr><td>cancel a commit already pushed</td><td>see <a href="#undo-deployment">Undo a bad deployment</a></td></tr></tbody></table>

<a id="pitfalls"></a>
### Common pitfalls

The rules of each domain are in [Core domains](#domains). These faults are easy to miss:

<table class="wide"><thead><tr><th>Pitfall</th><th>Rule and reason</th></tr></thead><tbody><tr><td>An effect that freezes during stops</td><td>The export reuses the last image while nothing moves. Declare an effect that moves with time in <code>sceneMovesWithTime</code> (<code>src/export/ExportController.tsx</code>).</td></tr><tr><td>Graphics memory that leaks</td><td>Create GPU resources in an effect and free them in its cleanup, never in <code>useMemo</code>. The garbage collector does not free them.</td></tr><tr><td>White tiles outside a country</td><td>A national server may answer a white image instead of an error. Give the source its <code>coverage</code> box.</td></tr><tr><td>A save dialog that does not open</td><td>The browser opens it only in direct response to a click. Call it before any <code>await</code> (<code>chooseVideoDestination</code> in <code>src/export/store.ts</code>).</td></tr></tbody></table>

**Where to look** `package.json` (scripts), `vite.config.ts` (build and tests), [CONTRIBUTING.md](Contributing) (conventions).

**How to modify** To add a CI check, add a job to `.github/workflows/ci.yml` with the first steps of the `lint` job.

<a id="recipes"></a>
## Recipes

A recipe lists the files to touch for one common change, in order. If you have never changed this project, start with [the guided change](#first-change). Then read [Add a setting, end to end](#recipe-setting): the other recipes build on it.

End every recipe with the same five checks:

- The checks of [Before each push](#before-push) pass.
- The change works in `npm run dev`, with the browser console open and no red error.
- A short export shows the same thing as the preview, if the change touches the film.
- `CHANGELOG.md` has a line under `## Unreleased`. Create this heading above the last version if it is missing.
- Both user guides (`docs/user-guide.html` and `docs/user-guide.fr.html`) describe what users see.

In the paths below, `<lang>` stands for the five folders `fr`, `en`, `es`, `it` and `de`.

<a id="first-change"></a>
### A first guided change

This exercise changes one French text, from the source file to the pull request. The text is « Gratuit et libre », on the home screen.

1. **Create a branch and start the app.**

   *terminal*

   ```
   git switch master
   git pull
   npm ci
   git switch -c feat/first-change
   npm run dev
   ```

   Expect `Switched to a new branch 'feat/first-change'`, then the address http://127.0.0.1:5173/.
2. **Open the address in Chrome.** If the texts are not in French, choose « Français » in the language menu of the top bar. Find « Gratuit et libre » on the home screen.
3. **Find the text in the code.** Leave the server running and open a second terminal in the same folder.

   *terminal*

   ```
   git grep -n "Gratuit et libre" -- src
   # src/i18n/fr/home.ts:4:  'empty.pointFree': 'Gratuit et libre',
   ```
4. **Change the text.** In `src/i18n/fr/home.ts`, write `'Gratuit et ouvert'`. Keep the key and the final comma. Save: the page shows the new text.
5. **Run the checks** of [Before each push](#before-push). Each command must end without an error.
6. **Look at your change, then commit it.**

   *terminal*

   ```
   git status                 # modified: src/i18n/fr/home.ts, and nothing else
   git diff                   # the old line after -, the new line after +
   git add src/i18n/fr/home.ts
   git commit -m "feat(i18n): the home screen says the app is open"
   ```
7. **Push the branch and open the pull request.**

   *terminal*

   ```
   git push -u origin feat/first-change
   gh pr create --fill        # prints the address of the pull request
   ```

   `--fill` copies the commit message, which is enough for this exercise. For a real change, use `gh pr create --web` and fill in the template.

   Open the address. The checks run at the bottom of the page, and your change is under *Files changed*.
8. **Finish.** For the exercise, click *Close pull request*, then clean up:

   *terminal*

   ```
   git switch master
   git branch -D feat/first-change                # deletes the branch on your computer
   git push origin --delete feat/first-change     # deletes it on GitHub
   ```

   For a real change, wait for the required checks, then merge. The arrow of the button offers two ways:

   - *Squash and merge* makes one commit of the whole branch. [CONTRIBUTING.md](Contributing) asks for this one.
   - *Create a merge commit* keeps each commit and adds one named `Merge pull request`. The latest pull requests used it.

   Both publish the website. Then clean up:

   *terminal*

   ```
   git switch master
   git pull                       # brings your merged change
   git branch -D <branch>
   ```

<a id="recipe-setting"></a>
### Add a setting, end to end

A setting is one value of the project that the user chooses in a panel. All settings live in the `Settings` object of the [store](#state). Undo, saving and loading work on the whole object, so they cover a new setting without extra code.

The model is `cloudShadows`, the checkbox « Ombres des nuages » of « Lumière » › « Atmosphère ». Search its name in `src/` to see every line below in place.

1. **Declare it** in `src/state/store.ts`: its type in the interface, its default in the constant.

   *src/state/store.ts, the type*

   ```
   export interface Settings {
     …
     /** cast shadows of the clouds on the terrain (atmosphere and weather or manual clouds only) */
     cloudShadows: boolean
     …
   }
   ```

   *src/state/store.ts, the default*

   ```
   export const DEFAULT_SETTINGS: Settings = {
     …
     cloudShadows: true,
     …
   }
   ```

   `npm run typecheck` now fails in `src/scene/TerrainLayer.test.tsx`. This is expected: the next step repairs it.
2. **Add the default to the two tests that list every setting:**

   - `src/state/store.test.ts`, in « setSetting updates one key and keeps the others »;
   - `src/scene/TerrainLayer.test.tsx`, in « engine options from settings ».
3. **Rewrite the two reference projects**, which hold every setting, and commit them:

   *terminal*

   ```
   BENCH_WRITE=1 npx vitest run src/project/bench.test.ts
   # changes bench/phone.opnflvr and bench/computer.opnflvr
   ```

   In PowerShell, run `$env:BENCH_WRITE = '1'` first, then the command, then `Remove-Item Env:BENCH_WRITE`.
4. **Tell the project file about it** in `src/project/document.ts`:

   - `SETTING_SECTIONS`: the tab named in the warning when a file holds a bad value. Here `cloudShadows: 'shell.tab.lumiere'`.
   - `SETTING_CHECKS`: only if a value of the right type can still be wrong, a number out of range for example. Example: `exposureEv: (v) => v >= -4 && v <= 4`.
   - `SETTING_UPGRADES`: only if you add a field to a setting that is already an object. It fills the field in older files.

   An older project without the setting takes the default. Leave `PROJECT_VERSION` as it is. If the new default changes the picture of older films, give the old value in `withLookOfItsTime`, in the same file.
5. **Write its label in the five languages**, in `src/i18n/<lang>/light.ts`:

   *src/i18n/fr/light.ts*

   ```
   'atmosphere.cloudShadows': 'Ombres des nuages',
   ```

   The code reads it as `t('light.atmosphere.cloudShadows')`: the file name, then the key.
6. **Add the control to its panel**, here `LightSettings` in `src/ui/SettingsPanel.tsx`.

   *src/ui/SettingsPanel.tsx, at the top of the component*

   ```
   const cloudShadows = useAppStore((s) => s.settings.cloudShadows)
   const setSetting = useAppStore((s) => s.setSetting)
   ```

   *src/ui/SettingsPanel.tsx, inside the PanelSection, shortened*

   ```
   <Checkbox checked={cloudShadows} onChange={(on) => setSetting('cloudShadows', on)}>
     {t('light.atmosphere.cloudShadows')}
   </Checkbox>
   ```

   Add the name to the `keys` of that `PanelSection`. The « Modifié » mark of the section then covers the setting. It is the ↺ button shown when a setting of the section differs from its default. A click resets the section.

   For a number, copy `nightLightEv` in the same component: a `SettingRow` around a `RangeField` with `min`, `max` and `step`.
7. **Use it where it acts.** A component of `src/scene/` reads it from the store. Here the frame loop of `src/scene/AtmosphereLayer.tsx` sets the strength of the shadows to zero when it is off:

   *src/scene/AtmosphereLayer.tsx*

   ```
   cloudShadowRef.current.value = cloudsOn && settings.cloudShadows ? weather.shadowStrength * cloudFadeAt(camera.position.y) : 0
   ```

   The modules of `src/flyover/` and `src/film/` never import the store. Pass them the value as an argument. The 3D view redraws by itself after a change of setting.
8. **Add the optional parts.**

   - Presets: put the name in its family of `PRESET_SCOPE_KEYS` (`src/project/presets.ts`), so that a preset saves it. Leave out what belongs to one outing.
   - Search: add the label key to `also` in the section's entry of `src/ui/searchSections.ts`, so that Ctrl+K finds it.
9. **Document it.** Add the name to the table « Settings » of [docs/project-format.md](Project-format#settings) and a line to the page of `docs/architecture/` for its domain. The user guides and the changelog are in the [five checks](#recipes) above.

**Verify.** Run `npx vitest run src/state src/project src/i18n src/scene/TerrainLayer.test.tsx`. In the app, change the setting and see its effect. Press Ctrl+Z: the previous value returns. Save the project, reload the page, open the file: the value is kept.

**To rename a setting or change its type**, follow [docs/project-format.md](Project-format#changing-the-format): older files need a conversion, called a migration.

<a id="recipe-key"></a>
### Add a keyframed setting

A keyframed setting changes along the track ([Keyframes and interpolation](#d-keys)). The model is `exposure`. First do the recipe above for the base value, here `exposureEv`.

1. In `src/film/paramKeys.ts`, add the name to `FILM_PARAMS`.
2. Run `npm run typecheck`. It lists the tables to complete in the same file: `PARAM_SPECS` (label, minimum, maximum, step, format) and `PARAM_LANE_LABELS`.
3. Give the base value in `paramBase`. A colour value of the film also goes in `GRADING_PARAMS`.
4. Add the texts `param.<name>` and `lane.<name>` to the five `src/i18n/<lang>/film.ts`.
5. Read the value where it acts with `paramAt(film, base, '<name>', atM)`. `atM` is the distance on the track, in metres. See `gl.toneMappingExposure` in `src/scene/AtmosphereLayer.tsx`.
6. In the panel, read and write the value with `useKeyedValue('<name>', base, setBase)` (`src/scene/usePacing.ts`). The slider then writes into the keyframes when there are some.
7. Put `<PanelKeys target={{ kind: 'param', param: '<name>' }} />` beside the slider. It shows the keyframe buttons. `target` receives an object: the outer braces hold a TypeScript value, the inner ones write the object. See `src/ui/GradingPanel.tsx`.
8. Add the base value to the list of `src/film/paramKeys.test.ts` (« bases come from the film-wide settings »).

**Verify.** Run `npx vitest run src/film/paramKeys.test.ts`. Put two keyframes with different values and play. The value slides from one to the other, and the timeline has a new lane. Export ten seconds and compare.

<a id="recipe-tab"></a>
### Add a rail panel or tab

The rail is the column of buttons at the left of the app. Each button opens a group of tabs. A tab shows a panel, and a panel is made of sections that fold.

#### A section in an existing tab

1. Wrap the controls in a `PanelSection` with a `title` and the `keys` of its settings. `min="confirme"` or `min="expert"` hides it from the simpler modes.
2. Add an entry to `SECTIONS` in `src/ui/searchSections.ts`, with the same title key and the same `min`.
3. Add the title to the five language files.

#### A new tab

Commit `97818fb`, which added « Mon film », is the example: `git show --stat 97818fb`.

1. In `src/ui/shell.ts`, add the id to `SHELL_TABS` and to a group of `TAB_GROUPS`.
2. In `src/App.tsx`, add its label and icon to `TAB_LABELS`, and its panel to `contents`. A new group also needs `GROUP_LABELS`.
3. Add `tab.<id>` (and `group.<id>`) to the five `src/i18n/<lang>/shell.ts`.
4. If you need a new icon, add its drawing to `PATHS` in `src/ui/icons.tsx`.
5. Write the panel in `src/ui/<Name>Panel.tsx`. Copy the nearest one.
6. In `src/ui/uiMode.ts`, give it a minimum mode in `HIDDEN_TABS` if the simpler modes must hide it.
7. Add it to `TABS`, `GROUPS` and `TAB_NAMES` in `e2e/run.mjs`.

**Verify.** Run `npx vitest run src/ui/shell.test.ts src/App.test.tsx`, then the e2e scenario `onglets`. Open the tab at desktop width, at phone width, and in the modes « Débutant », « Confirmé » and « Expert ».

<a id="recipe-i18n"></a>
### Add a translation key, or a language

1. Add the key to the French file of its domain, `src/i18n/fr/<domain>.ts`. French defines the list of keys.
2. Run `npm run typecheck`. It names the other files that miss the key.
3. Translate it in those files, with the same `{placeholders}`.
4. Use it: `const t = useT()` in a component, `import { t } from '../i18n'` elsewhere.

- **A value in the text.** Never join strings. Write the message `'Arrêt {n}'` and call `t('film.defaultHold', { n: 3 })`.
- **A plural.** Write `{ one: '…', other: '…' }` and pass `count`.
- **A table built at start-up.** Use a getter, a field computed each time the code reads it: `get label() { return t('…') }`. Otherwise the text stays in the first language.

**Verify.** Run `npx vitest run src/i18n`. Change the language in the app: the text follows.

#### A new language

1. Copy `src/i18n/en/` to a new folder and translate it. Rename the constant that its `index.ts` exports. Copy and translate `src/i18n/resume/en.ts` too.
2. Add the language to `LANGUAGES` (`src/i18n/languages.ts`) and to `loaders` (`src/i18n/index.ts`).
3. Run `npm run typecheck` and complete what it names. Then draw the flag in `src/ui/Flag.tsx`.
4. Add its folder to `ON_DEMAND_CHUNK` in `vite.config.ts`, and the language to `catalogs` in `src/i18n/i18n.test.ts`.

<a id="recipe-primitive"></a>
### Add a UI primitive (wrap a HeroUI component)

A primitive is a basic control (button, select, switch) in `src/ui/primitives/`. It wraps a component of HeroUI, the library of controls. The panels import the primitive, never the library. The model is the switch.

1. Create `src/ui/primitives/<Name>.tsx`. Import from `@heroui/react/<name>` and expose a short list of props. Start from `Switch.tsx`.
2. Create `src/ui/primitives/<name>.css` with the look, using only the variables of `src/ui/theme.css`.
3. Import both style sheets in `src/ui/theme.css`, beside those of the switch: `@heroui/styles/components/<name>.css`, then yours.
4. Export the component and its props type from `src/ui/primitives/index.ts`.
5. Write a test beside it. Start from `Tip.test.tsx`.

**Verify.** Use it in a panel. Reach it with Tab and operate it with the keyboard. Check the light and dark themes, the disabled state, and a target of 44 px on a phone.

<a id="recipe-palette"></a>
### Change the colour palette or the spacing scale

1. Change the variables of `src/ui/theme.css`, for the light and the dark theme. Never write a colour in a component.
2. Repeat the colours of the accent and of the top bar in `src/ui/appearance.ts`. The top bar colour is also in `index.html` (`theme-color`) and `public/manifest.webmanifest`.
3. Change the colours of `scripts/installer-assets.mjs`, then run `npm run installer-assets` to redraw the images of the installers.
4. Update `docs/charter.md`.

The colours drawn in the film are separate: `src/overlay/themes.ts`.

**Verify.** Each text keeps a contrast of 4.5:1 in both themes.

<a id="recipe-widget"></a>
### Add a film widget (an element of the overlay)

A widget is one element of the [overlay](#d-overlay). Preview and export call the same function, `drawOverlay`. The model is `minimap`.

1. **Describe its settings** in `src/overlay/settings.ts`:

   - an interface that extends `Sized`, which brings `enabled`, the anchor and the size;
   - its key in `OverlaySettings` and its default in `DEFAULT_OVERLAY`, with `enabled: false`;
   - its key in `OVERLAY_ADDED`, with the value that older projects get;
   - its key in `PLACED_WIDGETS` (it can be moved) and `STYLED_WIDGETS` (it can have its own colours);
   - its check in `isValidOverlay`.
2. **Prepare its data** in `src/overlay/data.ts`. `prepareOverlayTrack` computes once per track, `overlayFrameAt` once per frame. Skip this step if `OverlayFrame` already holds what you need.
3. **Draw it** in `src/overlay/draw.ts`, with a function `<name>Widget(p, frame, settings, opacity)`. It returns `null` when there is nothing to show. Otherwise it returns the size, the anchor and a `draw(x, y)` function. Take every colour and font from `p.theme`, every length from the unit `p.u`.
4. **Call it** in `collect`, inside `drawOverlay` (`src/overlay/compose.ts`), beside the line of the mini-map. The styles with a fixed layout draw their widgets in `src/overlay/structures.ts`. A new widget works in them without a change there.
5. **Add its group** to `src/ui/OverlayPanel.tsx`: copy the `WidgetGroup` of the mini-map. Complete `WIDGET_FONTS` in the same file.
6. **Add its texts** to the five `src/i18n/<lang>/overlay.ts`.
7. **Declare its movement**, only if it moves while the film is stopped: add its state to `overlayTimedState` in `src/overlay/draw.ts`. Otherwise the export repeats the same image.
8. **Extend the tests** `src/overlay/draw.test.ts` and `src/overlay/settings.test.ts`. Then rewrite the reference projects as in step 3 of [Add a setting](#recipe-setting).

**Verify.** Run `npx vitest run src/overlay src/project`. Turn the widget on in « Habillage ». Look at it in 16:9 and 9:16, in two styles, at its smallest and largest size. Open an older project: it loads without a warning. Export and compare with the preview.

<a id="recipe-look"></a>
### Add a look or a colour harmony

Both are a row in a table. The panel shows it by itself, and the project file does not change.

#### A look (« Ambiance »)

1. Add an entry to `LOOKS` in `src/scene/looks.ts`. Start from `...NEUTRAL` and give the sun, the clouds, the snow and the colours. `sun` is a moment of the day, not an hour.
2. Add its name, `looks.<id>`, to the five `src/i18n/<lang>/light.ts`.

**Verify.** Run `npx vitest run src/scene/looks.test.ts`. Apply the look in summer and in winter: the track stays readable.

#### A harmony (« Harmonie de couleurs »)

1. In `src/core/harmonies.ts`, add the id to `HarmonyId` and a row to `HARMONIES`: six line colours, the halo, the marker and the overlay. A line colour belongs to one harmony only, because `linesOf` finds the harmony from it.
2. Add its name, `harmony.<id>`, to the five `src/i18n/<lang>/overlay.ts`.

**Verify.** Run `npx vitest run src/project/harmony.test.ts`. It checks the contrasts.

<a id="recipe-tool"></a>
### Add a track tool

A tool is a [pure function](#state) and a panel. The model is `simplify`.

1. Write the function in `src/import/tools/<name>.ts`. It receives the segments of the track and returns new ones, or the same array when it has nothing to do. Never modify a point: copy it.
2. Add the id to `TOOL_IDS` in `src/import/tools/common.ts`. Then `npm run typecheck` lists the tables to complete, there and in `src/ui/TrackTools.tsx`. `INVALIDATED` names the figures corrected by hand that the tool makes wrong.
3. Write the panel in `src/ui/TrackTools.tsx`, around `ToolFrame`. Copy `SimplifyDialog`. `ToolFrame` brings the preview, the figures and « Appliquer ».
4. If the tool removes a stretch or reverses the track, say so in `anchors`, so that the film follows. If it reads the times, add it to `NEEDS_TIMES`.
5. Add `tools.<id>.name` and `tools.<id>.hint` to the five `src/i18n/<lang>/track.ts`.
6. Extend `src/import/tools/tools.test.ts`, and the list of ids in `src/ui/TrackTools.test.tsx`.

**Verify.** Run `npx vitest run src/import src/ui/TrackTools.test.tsx`. Apply the tool to a film with a stop: the stop keeps its place on the ground.

<a id="recipe-export"></a>
### Add an export format

#### A ratio or a platform

1. In `src/export/schedule.ts`, add an entry to `VIDEO_ASPECTS` (ratio) or to `PLATFORM_PRESETS` (platform). Copy the entry above it.
2. Add `aspect.<id>` or `platform.<id>` to the five `src/i18n/<lang>/video.ts`.
3. For a vertical ratio, add it to `VERTICAL_FORMATS` in `src/ui/safeZoneLayout.ts`.
4. Extend `src/export/schedule.test.ts`, which lists the sizes.

#### A codec

[WebCodecs](#webcodecs) explains what a codec is.

1. Add the id to `VIDEO_CODEC_CHOICES` in `src/export/schedule.ts`.
2. In `src/export/encoder.ts`, declare a candidate as `AV1_CANDIDATE` does and add it to `candidatesFor`. Complete `CODEC_NAMES` and `CODEC_BITRATE_FACTOR`.
3. Decide what Linux does in `nativeCodecOf` (`src/export/nativeEncoder.ts`). Return `null`, or add the `ffmpeg` options in `src-tauri/src/video.rs`.

#### Another kind of file

- **A film.** Write an object with the methods of `VideoEncodeSession` (`src/export/encoder.ts`): `addFrame`, `finish`, `cancel`. The model is `src/export/sequenceEncoder.ts`, « Séquence d’images PNG ». Choose it in `src/export/ExportController.tsx`, beside `createSequenceEncoder`.
- **A poster size.** Add an entry to `POSTER_FORMATS` in `src/poster/settings.ts`.

**Verify.** Run `npx vitest run src/export`. Export ten seconds with sound and open the file in a video player: check the duration and the picture size. Cancel an export halfway: no file is left.

<a id="recipe-source"></a>
### Add a data source (tiles, weather, landmarks)

The project accepts open sources only, without a key. Read the provider's terms before you write code.

#### Map images or elevation

1. **Request one tile**, with the header a web page sends:

   *terminal*

   ```
   curl -s -o tile.jpg -D - -H "Origin: https://example.org" "<address of a tile>"
   ```

   The answer must be 200 and contain `access-control-allow-origin`. Without that header, the browser refuses the image. Repeat outside the covered area and past the last zoom. Note what comes back.
2. **Add the entry** to `IMAGERY_SOURCES` or `TERRAIN_SOURCES` in `src/terrain/sources.ts`: address, zoom range, `coverage` box and `attribution`. Add `maxRequests` if the server is slow or asks for restraint.
3. **Add its name**, `sources.<id>.name`, to the five `src/i18n/<lang>/terrain.ts`.
4. **Allow the server** in `src-tauri/tauri.conf.json`: add its address to both `img-src` and `connect-src`.
5. **State the offline rule** in `OFFLINE_POLICIES` (`src/offline/policy.ts`). A source without an entry cannot be prepared for offline use.
6. **Pick it by country**, only if needed: add its outline to `src/geo/countryOutlines.ts`, which `defaultImageryFor` reads.
7. **Document it** in [docs/sources.md](Data-sources): licence, attribution, date and result of your tests. Add the credit to the README.

**Verify.** Run `npx vitest run src/terrain src/offline`. Import a track inside the area and one outside. Read the credit line in the view and in an exported film. Run `npm run tauri:dev`: a server missing from the list fails there.

**To retire a source**, delete its entry and add its id to `REMOVED_IMAGERY_SOURCES` in `src/project/document.ts`.

#### An Overpass server

[Landmarks and the Overpass servers](#d-landmarks) says what the app does when a server fails.

1. Put its address in `OVERPASS_ENDPOINTS` and in `connect-src`.
2. Complete `src/osm/overpass.test.ts`.
3. Complete the table « Backup servers, source by source » of `docs/sources.md`.

#### Another service (weather, places)

Start from `src/weather/openMeteo.ts`. It builds the address, reads the answer, keeps it in a cache and reports errors in the user's language. Then do steps 4 and 7 above, with `connect-src` only.

<a id="recipe-e2e"></a>
### Add an end-to-end scenario

Add a scenario for a path through several parts of the app. A single function needs a unit test instead.

1. Add an object to `SCENARIOS` in `e2e/run.mjs`, after a scenario that leaves the page in the state you need. This one exists, shortened here:

   *e2e/run.mjs*

   ```
   {
     id: 'heure',
     title: 'Réglages › Timeline : « Afficher l’heure enregistrée » …',
     async run({ page }) {
       await showTab(page, 'reglages')
       const toggle = await switchOf(page, 'reglages', "Afficher l'heure enregistrée")
       await toggle.evaluate((el) => el.click())
       await page.waitForSelector('[data-testid="timeline-clock"]', { visible: true, timeout: STEP_MS })
       await toggle.evaluate((el) => el.click())   // leaves the page as it was
     },
   },
   ```
2. Read the names. `page` is the browser tab that the script drives. `data-testid` is an attribute that names an element for the tests. `'[data-testid="timeline-clock"]'` selects the element with that name.
3. Use the helpers at the top of the file: `showTab`, `clickButton`, `switchOf`, `until`, `waitForScene`, `waitForDownload`, `assert`.
4. Wait for a condition with `until`, never for a fixed time.
5. Find elements by `data-testid`, role or French label.
6. Put back what you changed: the next scenario uses the same page. For another screen size, open a page with `newPage()`, as the scenario `mobile` does.

**Verify.** Run it alone with `OPENFLYOVER_E2E_ONLY=<id> npm run e2e`, then the whole suite. Break the feature on purpose: the scenario must fail.

<a id="recipe-upgrade"></a>
### Upgrade a dependency

Dependabot does the small updates ([Dependency updates](#release)). This recipe is for the others.

1. List what is behind: `npm outdated`.
2. Read the release notes of the package, the breaking changes above all.
3. Install one package, or one group that moves together: `npm install <package>@<version>`. It changes `package.json` and `package-lock.json`.
4. For a Rust package, run `cargo update -p <crate>` in `src-tauri/`. For a major version, edit `Cargo.toml` first.
5. Run the checks of [Before each push](#before-push) and the e2e suite. Commit the lock file with the rest.
6. Run `npm run notices` and read the licences that changed. Do not add a GPL or AGPL package.

<table class="wide"><thead><tr><th>Package</th><th>Watch for</th></tr></thead><tbody><tr><td><code>three</code>, <code>@react-three/*</code>, <code>postprocessing</code>, <code>@takram/*</code></td><td>Upgrade them together. Look at the colours, sky, clouds and shadows: no test sees a change of picture.</td></tr><tr><td><code>mediabunny</code></td><td>It writes the video files. Export MP4 and WebM with sound, and play both.</td></tr><tr><td><code>@tauri-apps/*</code></td><td>Upgrade the npm packages and the Rust packages together. Test the installed app.</td></tr><tr><td><code>@heroui/*</code>, <code>tailwindcss</code></td><td>Look at every primitive, light and dark, desktop and phone.</td></tr><tr><td><code>typescript</code></td><td><code>package.json</code> holds it to one minor version (<code>~7.1.2</code>). A new one may report new errors.</td></tr></tbody></table>

**Verify.** Export the same project before and after the upgrade and look at both films. To undo before the commit, run `git restore package.json package-lock.json`, then `npm ci`.

**Where to look** `git log --oneline -- <file>` lists the commits that touched a file. `git show --stat <commit>` lists the files of a commit. Before a change, read the last commit of the same kind.

**How to modify** When a change needs a file that its recipe does not name, add it to the recipe.

<a id="glossary"></a>
## Glossary

The words of the project, each with its French label in the interface. [Part 3](#mental-model) explains the words of the web and of 3D.

<a id="gl-project"></a>
### Project vocabulary (English, with the French UI word)

#### Track

« Trace »: the recorded outing, points with a position, a height and often a time.

#### Film

« Film »: everything on the timeline, from the first shot to the last.

#### Shot

« Plan »: the opening or the closing of the film, with its own camera move.

#### Stop

« Arrêt »: the marker waits at a place while the film goes on.

#### Keyframe

« Image clé »: a value set at one point of the track.

#### Marker

« Marqueur »: the figure or dot that follows the track.

#### Play area

« Zone de lecture »: the part of the timeline that the preview loops in. The export can be limited to it.

#### Lane

« Piste »: one row of the timeline.

#### Landmark

« Repère »: a summit, a pass, a lake or another place near the track.

#### Label

« Étiquette »: the name drawn in the 3D view beside a landmark.

#### Overlay

« Habillage »: everything drawn over the 3D view.

#### Widget

One element of the overlay: counters, profile, mini-map.

#### Look

« Ambiance »: a set of values for the light, the sky and the colours.

#### Harmony

« Harmonie de couleurs »: a set of colours for the tracks, the marker, the labels and the overlay.

#### Stage

« Étape »: one of several tracks flown one after the other.

#### Preset

« Préréglage »: a saved group of settings to apply to another project.

#### Project

« Projet »: the tracks, the settings and the film, in an `.opnflvr` file.

#### Offline pack

« Hors ligne »: the tiles around a track, downloaded in advance.

<a id="unknowns"></a>
### What the repository does not say

- Why Tauri was chosen.
- Whether the macOS and Linux desktop apps run well: GitHub builds them, and no document reports a run on a real machine.

**Where to look** [docs/user-guide.html](User-guide) explains the same words to users.

**How to modify** Add a word here when the handbook starts to use it. Give the French label if the interface has one.

---

*This page has 7 diagrams left out of the wiki: see them in [the original page](https://github.com/OpenFlyOver/openflyover/blob/master/docs/handbook/index.html).*
