# Artifact Player

A single-file, fully-offline player for **Claude artifacts** — paste or open an
HTML / JSX / TSX artifact and it runs instantly in your browser, with live
syntax highlighting and a streaming-playback simulation.

It's a standalone re-implementation of the runtime inside `ArtifactPlayer.app`:
Babel compiles JSX + TypeScript in the browser, React 18 mounts the
default-exported component, and a `require()` shim degrades dozens of common npm
packages gracefully so missing imports don't crash the render.

## Features

- **Runs HTML, React JSX, and TypeScript TSX** artifacts out of the box.
- **Live syntax highlighting** in the source pane (self-contained tokenizer, no dependency).
- **Streaming playback** — the single `Run` action types the source out
  character-by-character while the preview builds up on screen in step:
  - React: renders the full component hidden, then unveils elements in document order.
  - HTML: loads the doc, then reveals body elements progressively.
- **Graceful dependency stubs** for lucide-react, shadcn/Radix UI, framer-motion,
  recharts/d3/three, react-markdown, date-fns, and more.
- **Built-in samples** covering each runtime code path.
- **100% offline** — React, ReactDOM, Babel, and Tailwind are vendored in `lib/`.
  No CDN, no network.

## Usage

The preview iframe and relative paths need an `http://` origin (not `file://`),
so serve the folder over a local HTTP server:

```sh
cd artifact-player
python3 -m http.server 8777
# then open http://127.0.0.1:8777/artifact-player.html
```

## Layout

```
artifact-player/
├── artifact-player.html   # the whole app (UI + runtime + samples)
└── lib/                   # vendored runtimes (react, react-dom, babel, tailwind)
```

## Security note

The preview iframe uses `allow-scripts` + `allow-same-origin` and is served
same-origin, so artifact code is **not** sandboxed from the host page (it can
reach `window.parent`). `allow-same-origin` is required to drive the
progressive-reveal streaming. Fine for your own / trusted artifacts — **do not
run untrusted code** here.

## License

MIT
