# WebGL Experiments

A collection of Unity WebGL builds and small web pages, hosted as static files.

> The repository name says "webXR", but the contents are Unity WebGL builds and plain web pages, not WebXR experiences.

## Contents

| Folder or file | What it is |
|---|---|
| `containervisualization/v15`, `v29` | Two builds of a container visualization / booking experience |
| `Mobile-Touchpad` | WebGL build of the Mobile Touchpad app |
| `TandavTonic` | WebGL build of a game |
| `greenlam` | WebGL product experience build |
| `TimeCalculator` | WebGL time calculator build |
| `incometaxcalculator.html` | Standalone income tax calculator page |

Each build folder holds the Unity loader, framework, data and wasm files (`Build/`, `TemplateData/`) plus an `index.html`.

## Running

Serve the folder with any static web server (WebGL builds need HTTP, not `file://`):

```bash
npx serve .
```

Then open a build's folder in the browser.
