# hypernova-rive

Reusable [Rive](https://rive.app) assets by HyperNova. Each asset has its own
folder under `assets/<asset-name>/`.

> [!IMPORTANT]
> **A `.riv` file is not an image or a video.** It is a Rive runtime file:
> vector art plus timelines and a state machine. Browsers, `<img>` tags and
> video players cannot show it. To render it, install a **Rive runtime** in
> the app that uses it:
>
> | Target | Package |
> |---|---|
> | Plain HTML / JavaScript | [`@rive-app/canvas`](https://www.npmjs.com/package/@rive-app/canvas) (or [`@rive-app/webgl2`](https://www.npmjs.com/package/@rive-app/webgl2) for the WebGL2 renderer) |
> | React (+ TypeScript) | [`@rive-app/react-canvas`](https://www.npmjs.com/package/@rive-app/react-canvas) (or `@rive-app/react-webgl2`) |
> | Go | No Go runtime exists. A Go server serves the `.riv` file, and the page it renders loads a web runtime, as in the [example below](#2-go-serve-the-asset-and-render-it-in-a-template). |
> | iOS, Android, Flutter, React Native, Unity and others | See [Rive runtimes](https://rive.app/docs/runtimes/getting-started). |
>
> The assets here use **data binding** (view models) to drive their state
> machines. Use a current runtime: the examples pin `@rive-app/canvas@2.57.1`
> and `@rive-app/react-canvas@4.42.0`.
>
> **No CDN needed.** Every example serves the `.riv` files **and** the runtime
> (`rive.js` + `rive.wasm`) from your own server. The web runtimes fetch
> `rive.wasm` from unpkg/jsdelivr **by default, even when installed from npm**,
> so each example calls `RuntimeLoader.setWasmUrl(...)` to load it locally.
> See [Self-hosting the runtime](#self-hosting-the-runtime-no-cdn).

## Assets

| Asset | Preview | Artboard | State machine | View model properties |
|---|---|---|---|---|
| [`robot1`](assets/robot1/) | ![robot1](assets/robot1/preview.png) | `Robot1` | `Robot1 SM` | `walking` (bool), `happy` (bool), `wave` (trigger), `eyeColor` (color) |
| [`robot2`](assets/robot2/) | ![robot2](assets/robot2/preview.png) | `Robot2` | `Robot2 SM` | `hasTablet` (bool), `mode` (enum: `Idle`, `WatchingTablet`, `Happy`, `Surprised`) |

Each asset folder has its own `README.md` listing its artboards, timelines,
state machine layers and view model properties, along with how to rebuild it.

## Repository layout

```
.
├── README.md
├── .gitattributes          # *.riv binary, so line-ending conversion cannot corrupt a .riv
└── assets/
    ├── robot1/             # one folder per asset: assets/<slug>/
    │   ├── robot1.riv      # the built runtime file (load this one)
    │   ├── preview.png
    │   ├── README.md       # artboard / state machine / view model contract
    │   └── source/         # Rive CLI project: rive.yaml + scene.rml
    └── robot2/
        ├── robot2.riv      # built with `rive assets/robot2/source --publish`
        ├── preview.png
        ├── README.md       # rig hierarchy, state machine blueprint, export tips
        ├── svg/robot2.svg  # optional: clean layered vector source the scene was converted from
        └── source/
```

### Adding an asset

Follow the same pattern for each new asset, for example `assets/robot2/`:

1. `rive create assets/robot2/source`, then set `name: robot2` and
   `output: { dir: .. }` in `source/rive.yaml`.
2. Author the scene, then check it with `rive assets/robot2/source --verify`.
3. Build it with `rive assets/robot2/source --publish`, which writes
   `assets/robot2/robot2.riv`.
4. Add `assets/robot2/README.md` with the runtime contract, and add a row to the
   table above.

## Using an asset

The examples use `robot1`. For another asset, change the path, artboard, state
machine and property names. For example, `robot2` takes an enum and a boolean:

```js
const r = new rive.Rive({
  src: "assets/robot2/robot2.riv",
  canvas,
  artboard: "Robot2",
  stateMachine: "Robot2 SM",
  autoplay: true,
  autoBind: true,
  layout: new rive.Layout({ fit: rive.Fit.Contain, alignment: rive.Alignment.BottomCenter }),
  onLoad: () => {
    r.resizeDrawingSurfaceToCanvas();
    r.viewModelInstance.enum("mode").value = "Happy"; // Idle | WatchingTablet | Happy | Surprised
    r.viewModelInstance.boolean("hasTablet").value = false;
  },
});
```

In React, use `useViewModelInstanceEnum("mode", rive?.viewModelInstance)`. It
returns `{ value, setValue, values }`.

### Self-hosting the runtime (no CDN)

A web page needs three runtime files next to your `.riv` assets. All three come
from the `@rive-app/canvas` npm package (MIT licensed):

| File | Purpose |
|---|---|
| `rive.js` | The JavaScript API (a UMD build that defines a global `rive` when loaded with a `<script>` tag) |
| `rive.wasm` | The renderer and state machine engine |
| `rive_fallback.wasm` | Used only if `rive.wasm` fails to load, for example on older CPUs or browsers |

`rive.js` and the `.wasm` files must come from **the same package version**.
Copy them into your static folder (here `static/rive/`). `npm pack` downloads
the package without creating a project:

```bash
mkdir -p static/rive
```

```bash
npm pack @rive-app/canvas@2.57.1
```

```bash
tar -xzf rive-app-canvas-2.57.1.tgz
```

```bash
cp package/rive.js package/rive.wasm package/rive_fallback.wasm static/rive/
```

```bash
rm -rf package rive-app-canvas-2.57.1.tgz
```

For the WebGL2 renderer, use `@rive-app/webgl2` instead. Its files have the
same names and it has the same API.

Then, **before creating the first `Rive` instance**, point the runtime at your
copies. Otherwise it downloads `rive.wasm` from a CDN:

```js
rive.RuntimeLoader.setWasmUrl("/static/rive/rive.wasm");
rive.RuntimeLoader.setWasmFallbackUrl("/static/rive/rive_fallback.wasm"); // or null to disable
```

To check that nothing comes from a CDN, open the browser's Network tab and
reload. Every request should go to your own origin.

### 1. HTML (vanilla JavaScript)

This assumes the repository root is your web root, with the runtime copied to
`static/rive/` as shown above. Serve it over HTTP, for example with
`python3 -m http.server` from the repository root. Browsers will not `fetch()`
a `.riv` or `.wasm` file from a `file://` URL.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>robot1</title>
  <style>
    #robot { width: 400px; height: 520px; }
  </style>
</head>
<body>
  <canvas id="robot" width="400" height="520"></canvas>

  <div>
    <label><input type="checkbox" id="walking" /> walking</label>
    <label><input type="checkbox" id="happy" /> happy</label>
    <button id="wave">wave</button>
    <input type="color" id="eyeColor" value="#5cf2e0" />
  </div>

  <!-- Self-hosted Rive web runtime (canvas renderer), copied from @rive-app/canvas@2.57.1 -->
  <script src="static/rive/rive.js"></script>
  <script>
    // Load the WebAssembly from this server, not the default CDN.
    // This must run before the first `new rive.Rive(...)`.
    rive.RuntimeLoader.setWasmUrl("static/rive/rive.wasm");
    rive.RuntimeLoader.setWasmFallbackUrl("static/rive/rive_fallback.wasm");

    const canvas = document.getElementById("robot");

    const r = new rive.Rive({
      src: "assets/robot1/robot1.riv",
      canvas,
      artboard: "Robot1",
      stateMachine: "Robot1 SM",
      autoplay: true,
      autoBind: true, // bind the file's default view model instance
      layout: new rive.Layout({
        fit: rive.Fit.Contain,
        alignment: rive.Alignment.BottomCenter,
      }),
      onLoad: () => {
        // Match the drawing surface to the canvas's CSS size × devicePixelRatio.
        r.resizeDrawingSurfaceToCanvas();

        const vmi = r.viewModelInstance; // the bound "Robot1" instance
        const walking = vmi.boolean("walking");
        const happy = vmi.boolean("happy");
        const wave = vmi.trigger("wave");
        const eyeColor = vmi.color("eyeColor");

        document.getElementById("walking").onchange = (e) => (walking.value = e.target.checked);
        document.getElementById("happy").onchange = (e) => (happy.value = e.target.checked);
        document.getElementById("wave").onclick = () => wave.trigger();
        document.getElementById("eyeColor").oninput = (e) => {
          const hex = e.target.value; // "#rrggbb"
          eyeColor.rgb(
            parseInt(hex.slice(1, 3), 16),
            parseInt(hex.slice(3, 5), 16),
            parseInt(hex.slice(5, 7), 16),
          );
        };
      },
      onLoadError: (err) => console.error("Could not load robot1.riv", err),
    });

    window.addEventListener("resize", () => r.resizeDrawingSurfaceToCanvas());
  </script>
</body>
</html>
```

For the WebGL2 renderer, copy the three files from `@rive-app/webgl2` instead.
The code stays the same.

### 2. Go (serve the asset and render it in a template)

No Go Rive runtime exists. The Go server serves the `.riv` files **and** the
web runtime (`rive.js`, `rive.wasm`, `rive_fallback.wasm`), and renders an HTML
template. The browser then draws the asset with that runtime. Nothing is
fetched from a CDN.

This example embeds everything in the binary with `embed.FS`. `//go:embed`
cannot reach outside the module, so the Go package must sit in a directory that
contains both folders:

```
yourapp/
├── main.go
├── assets/          # this repo's assets/ folder (copied in, or see the submodule note below)
│   └── robot1/robot1.riv
└── static/rive/     # rive.js, rive.wasm, rive_fallback.wasm from @rive-app/canvas@2.57.1
```

To get `static/rive/`, follow
[Self-hosting the runtime](#self-hosting-the-runtime-no-cdn). If you add this
repository as a git submodule, for example at `./hypernova-rive`, change the
embed pattern to `hypernova-rive/assets/*/*.riv` and the `fs.Sub` root to
`hypernova-rive/assets`. `//go:embed` does not follow symlinks.

```go
// main.go
package main

import (
	"embed"
	"html/template"
	"io/fs"
	"log"
	"mime"
	"net/http"
)

// Every built .riv file (assets/<slug>/<slug>.riv) and the self-hosted runtime.
//
//go:embed assets/*/*.riv static/rive/rive.js static/rive/rive.wasm static/rive/rive_fallback.wasm
var files embed.FS

var dashboard = template.Must(template.New("dashboard").Parse(`<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{{.Title}}</title>
  <style>canvas { width: 400px; height: 520px; }</style>
</head>
<body>
  <h1>{{.Title}}</h1>
  <canvas id="robot" width="400" height="520"></canvas>

  <script src="/static/rive/rive.js"></script>
  <script>
    // Load the WebAssembly from this server, not the default CDN.
    rive.RuntimeLoader.setWasmUrl("/static/rive/rive.wasm");
    rive.RuntimeLoader.setWasmFallbackUrl("/static/rive/rive_fallback.wasm");

    const r = new rive.Rive({
      src: {{.RivURL}},
      canvas: document.getElementById("robot"),
      artboard: {{.Artboard}},
      stateMachine: {{.StateMachine}},
      autoplay: true,
      autoBind: true,
      layout: new rive.Layout({ fit: rive.Fit.Contain }),
      onLoad: () => {
        r.resizeDrawingSurfaceToCanvas();
        // Values from the server, passed through the template.
        r.viewModelInstance.boolean("walking").value = {{.Walking}};
        r.viewModelInstance.boolean("happy").value = {{.Happy}};
      },
    });
  </script>
</body>
</html>`))

type dashboardData struct {
	Title        string
	RivURL       string
	Artboard     string
	StateMachine string
	Walking      bool
	Happy        bool
}

func main() {
	// .riv has no registered MIME type, so serve it as opaque binary.
	// Browsers compile .wasm fastest when it is served as application/wasm.
	for ext, typ := range map[string]string{
		".riv":  "application/octet-stream",
		".wasm": "application/wasm",
	} {
		if err := mime.AddExtensionType(ext, typ); err != nil {
			log.Fatal(err)
		}
	}

	assets, err := fs.Sub(files, "assets")
	if err != nil {
		log.Fatal(err)
	}
	static, err := fs.Sub(files, "static")
	if err != nil {
		log.Fatal(err)
	}

	mux := http.NewServeMux()

	// GET /assets/robot1/robot1.riv
	mux.Handle("GET /assets/", http.StripPrefix("/assets/",
		cacheFor(http.FileServerFS(assets))))

	// GET /static/rive/rive.js, /static/rive/rive.wasm, /static/rive/rive_fallback.wasm
	mux.Handle("GET /static/", http.StripPrefix("/static/",
		cacheFor(http.FileServerFS(static))))

	// GET / renders the dashboard template.
	mux.HandleFunc("GET /{$}", func(w http.ResponseWriter, r *http.Request) {
		err := dashboard.Execute(w, dashboardData{
			Title:        "Robot status",
			RivURL:       "/assets/robot1/robot1.riv",
			Artboard:     "Robot1",
			StateMachine: "Robot1 SM",
			Walking:      true,
			Happy:        r.URL.Query().Get("happy") == "1",
		})
		if err != nil {
			log.Printf("render dashboard: %v", err)
		}
	})

	log.Println("listening on http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", mux))
}

// cacheFor lets browsers cache the .riv and runtime files for a day.
func cacheFor(h http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Cache-Control", "public, max-age=86400")
		h.ServeHTTP(w, r)
	})
}
```

`html/template` escapes each `{{.X}}` for the context it appears in. Inside the
`<script>` block, strings become quoted JavaScript strings and booleans become
`true`/`false`. The method-and-path patterns (`GET /{$}`) and
`http.FileServerFS` need **Go 1.22+**.

To read the files from disk instead of embedding them, for example during
development, use:

```go
mux.Handle("GET /assets/", http.StripPrefix("/assets/",
	http.FileServer(http.Dir("path/to/hypernova-rive/assets"))))
mux.Handle("GET /static/", http.StripPrefix("/static/",
	http.FileServer(http.Dir("path/to/static"))))
```

### 3. React + TypeScript

```bash
npm install @rive-app/react-canvas@4.42.0
```

`@rive-app/react-canvas` bundles `rive.js` into your app, but at runtime it
still downloads `rive.wasm` from a CDN unless you tell it otherwise. To serve
the `.wasm` yourself, copy it into your app's static `public/` folder. Vite,
Create React App and Next.js all serve that folder at `/`. Use a small script,
so the copy always matches the version npm installed:

```js
// scripts/copy-rive-wasm.mjs
import { copyFileSync, mkdirSync } from "node:fs";
import { createRequire } from "node:module";
import { dirname, join } from "node:path";

const require = createRequire(import.meta.url);
// Resolve the copy of @rive-app/canvas that @rive-app/react-canvas itself uses
// (react-canvas pins an exact version), so the JS and the .wasm always match.
const fromReactCanvas = createRequire(require.resolve("@rive-app/react-canvas"));
const canvasDir = dirname(fromReactCanvas.resolve("@rive-app/canvas/package.json"));

mkdirSync("public/rive", { recursive: true });
for (const file of ["rive.wasm", "rive_fallback.wasm"]) {
  copyFileSync(join(canvasDir, file), join("public/rive", file));
}
console.log(`copied Rive wasm from ${canvasDir} to public/rive/`);
```

```jsonc
// package.json: re-copy after every install or upgrade
{
  "scripts": {
    "postinstall": "node scripts/copy-rive-wasm.mjs"
  }
}
```

Run `npm install` once more, or `node scripts/copy-rive-wasm.mjs`, and add
`public/rive/` to `.gitignore` if you don't want to commit the copies.

`useRive` creates the Rive instance when the canvas mounts. It calls
`rive.cleanup()` when the component unmounts, which stops the render loop and
frees the WebAssembly objects, so the hook-based component needs no manual
teardown.

```tsx
// Robot1.tsx
import { useEffect } from "react";
import {
  Alignment,
  Fit,
  Layout,
  RuntimeLoader,
  useRive,
  useViewModelInstanceBoolean,
  useViewModelInstanceColor,
  useViewModelInstanceTrigger,
} from "@rive-app/react-canvas";

// Load the WebAssembly from public/rive/ (see scripts/copy-rive-wasm.mjs), not
// the default CDN. Module scope runs before any component creates a Rive
// instance. Put this in your app's entry file if several components use Rive.
RuntimeLoader.setWasmUrl("/rive/rive.wasm");
RuntimeLoader.setWasmFallbackUrl("/rive/rive_fallback.wasm");

// The bundler copies the .riv and returns its URL. With Vite this import works
// as written. Other bundlers need an asset/resource rule for .riv (see the
// `declare module` note below). You can also serve the file statically and pass
// "/assets/robot1/robot1.riv".
import robot1Url from "../hypernova-rive/assets/robot1/robot1.riv?url";

export interface Robot1Props {
  walking?: boolean;
  happy?: boolean;
  /** Eye and core colour as [r, g, b], 0–255. */
  eyeColor?: [number, number, number];
  /** Increment this number to play the wave once. */
  waveCount?: number;
  className?: string;
}

export function Robot1({
  walking = false,
  happy = false,
  eyeColor,
  waveCount = 0,
  className,
}: Robot1Props) {
  const { rive, RiveComponent } = useRive({
    src: robot1Url,
    artboard: "Robot1",
    stateMachine: "Robot1 SM",
    autoplay: true,
    autoBind: true, // binds the file's default "Robot1" view model instance
    layout: new Layout({ fit: Fit.Contain, alignment: Alignment.BottomCenter }),
  });

  // Each hook returns a no-op until the file has loaded.
  const vmi = rive?.viewModelInstance;
  const { setValue: setWalking } = useViewModelInstanceBoolean("walking", vmi);
  const { setValue: setHappy } = useViewModelInstanceBoolean("happy", vmi);
  const { setRgb: setEyeRgb } = useViewModelInstanceColor("eyeColor", vmi);
  const { trigger: wave } = useViewModelInstanceTrigger("wave", vmi);

  useEffect(() => setWalking(walking), [walking, setWalking]);
  useEffect(() => setHappy(happy), [happy, setHappy]);
  useEffect(() => {
    if (eyeColor) setEyeRgb(...eyeColor);
  }, [eyeColor?.[0], eyeColor?.[1], eyeColor?.[2], setEyeRgb]);
  useEffect(() => {
    if (waveCount > 0) wave();
  }, [waveCount, wave]);

  return (
    <div className={className} style={{ width: 400, height: 520 }}>
      <RiveComponent aria-label="robot1 animated robot" role="img" />
    </div>
  );
}
```

```tsx
// App.tsx
import { useState } from "react";
import { Robot1 } from "./Robot1";

export default function App() {
  const [walking, setWalking] = useState(false);
  const [waves, setWaves] = useState(0);

  return (
    <>
      <Robot1 walking={walking} happy={waves > 0} waveCount={waves} />
      <button onClick={() => setWalking((w) => !w)}>{walking ? "Stop" : "Walk"}</button>
      <button onClick={() => setWaves((n) => n + 1)}>Wave</button>
    </>
  );
}
```

If TypeScript reports that it cannot find the `.riv?url` module, and your
bundler does not supply types for `?url`, add a declaration:

```ts
// riv.d.ts
declare module "*.riv?url" {
  const url: string;
  export default url;
}
```

#### Without hooks (explicit cleanup)

Use this form when you want to manage the `Rive` instance yourself. It imports
the classes through `@rive-app/react-canvas`, which re-exports all of
`@rive-app/canvas`, so it shares the same runtime and the same `setWasmUrl`
settings as the hook-based component:

```tsx
import { useEffect, useRef } from "react";
import { Fit, Layout, Rive, RuntimeLoader } from "@rive-app/react-canvas";

// Self-hosted wasm, as above. Skip this if your entry file already does it.
RuntimeLoader.setWasmUrl("/rive/rive.wasm");
RuntimeLoader.setWasmFallbackUrl("/rive/rive_fallback.wasm");

export function Robot1Canvas({ src, walking }: { src: string; walking: boolean }) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const riveRef = useRef<Rive | null>(null);
  const walkingRef = useRef(walking); // latest prop, read once the file loads
  walkingRef.current = walking;

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const r = new Rive({
      src,
      canvas,
      artboard: "Robot1",
      stateMachine: "Robot1 SM",
      autoplay: true,
      autoBind: true,
      layout: new Layout({ fit: Fit.Contain }),
      onLoad: () => {
        r.resizeDrawingSurfaceToCanvas();
        const prop = r.viewModelInstance?.boolean("walking");
        if (prop) prop.value = walkingRef.current;
      },
    });
    riveRef.current = r;

    const onResize = () => r.resizeDrawingSurfaceToCanvas();
    window.addEventListener("resize", onResize);

    return () => {
      window.removeEventListener("resize", onResize);
      r.cleanup(); // stop rendering and free the WebAssembly objects
      riveRef.current = null;
    };
  }, [src]);

  // Later prop changes. Before the file loads, viewModelInstance is null, and
  // onLoad applies the latest value instead.
  useEffect(() => {
    const prop = riveRef.current?.viewModelInstance?.boolean("walking");
    if (prop) prop.value = walking;
  }, [walking]);

  return <canvas ref={canvasRef} width={400} height={520} style={{ width: 400, height: 520 }} />;
}
```

## License

2026 Copyright HyperNova LLC
