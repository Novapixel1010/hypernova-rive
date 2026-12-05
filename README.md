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

## Assets

| Asset | Preview | Artboard | State machine | View model properties |
|---|---|---|---|---|
| [`robot1`](assets/robot1/) | ![robot1](assets/robot1/preview.png) | `Robot1` | `Robot1 SM` | `walking` (bool), `happy` (bool), `wave` (trigger), `eyeColor` (color) |

Each asset folder has its own `README.md` listing its artboards, timelines,
state machine layers and view model properties, along with how to rebuild it.

## Repository layout

```
.
├── README.md
├── .gitattributes          # *.riv binary, so line-ending conversion cannot corrupt a .riv
└── assets/
    └── robot1/             # one folder per asset: assets/<slug>/
        ├── robot1.riv      # the built runtime file (load this one)
        ├── preview.png
        ├── README.md       # artboard / state machine / view model contract
        └── source/         # Rive CLI project: rive.yaml + scene.rml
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
machine and property names.

### 1. HTML (vanilla JavaScript)

The page loads the runtime from a CDN. Serve it over HTTP, for example with
`python3 -m http.server` from the repository root. Browsers will not `fetch()`
a `.riv` file from a `file://` URL.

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

  <!-- Rive web runtime (canvas renderer). Pin the version you tested with. -->
  <script src="https://unpkg.com/@rive-app/canvas@2.57.1"></script>
  <script>
    const canvas = document.getElementById("robot");

    const r = new rive.Rive({
      src: "assets/robot1/robot1.riv",
      canvas,
      artboard: "Robot1",
      stateMachines: "Robot1 SM",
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

For the WebGL2 renderer, load `https://unpkg.com/@rive-app/webgl2@2.57.1`
instead. The API is the same.

### 2. Go (serve the asset and render it in a template)

No Go Rive runtime exists. The Go server serves the `.riv` file with the right
headers and renders an HTML template, and the browser loads a web runtime to
draw it.

This example embeds the asset in the binary with `embed.FS`. `//go:embed`
cannot reach outside the module, so the Go package must sit in a directory that
contains `assets/`. The usual way is to vendor this repository as a git
submodule, for example at `./hypernova-rive`, and embed
`hypernova-rive/assets/robot1/robot1.riv`. The example assumes `main.go` sits
next to `assets/`.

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

// Embed every built .riv file. Each asset lives in assets/<slug>/<slug>.riv.
//
//go:embed assets/*/*.riv
var rivFiles embed.FS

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

  <script src="https://unpkg.com/@rive-app/canvas@2.57.1"></script>
  <script>
    const r = new rive.Rive({
      src: {{.RivURL}},
      canvas: document.getElementById("robot"),
      artboard: {{.Artboard}},
      stateMachines: {{.StateMachine}},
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
	// .riv has no registered MIME type. Serve it as opaque binary.
	if err := mime.AddExtensionType(".riv", "application/octet-stream"); err != nil {
		log.Fatal(err)
	}

	assets, err := fs.Sub(rivFiles, "assets")
	if err != nil {
		log.Fatal(err)
	}

	mux := http.NewServeMux()

	// GET /assets/robot1/robot1.riv
	mux.Handle("GET /assets/", http.StripPrefix("/assets/",
		cacheFor(http.FileServerFS(assets))))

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

// cacheFor lets browsers cache the .riv files for a day.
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
```

### 3. React + TypeScript

```bash
npm install @rive-app/react-canvas@4.42.0
```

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
  useRive,
  useViewModelInstanceBoolean,
  useViewModelInstanceColor,
  useViewModelInstanceTrigger,
} from "@rive-app/react-canvas";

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
    stateMachines: "Robot1 SM",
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

Use this form with `@rive-app/canvas` directly, for example when React does not
own the canvas:

```tsx
import { useEffect, useRef } from "react";
import { Fit, Layout, Rive } from "@rive-app/canvas";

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
      stateMachines: "Robot1 SM",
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
