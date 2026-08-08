# TDOTDH Nonomino Field Guide

Portable runtime for the opinionated `island-of/SEDLEC-00Q` source and the Qadence Tessel phase-space corpus collected as `bestiary-of/QADENCE_TESSEL/of/OTTOBOT`.

## Current v1 handoff

Download the runtime bundle from this repository:

- `dist/tdotdh-field-guide-runtime-2026-08-08.zip`

It is a static web app. Unpack it and serve the directory with:

```text
python -m http.server 5174 --bind 0.0.0.0
```

Open `http://127.0.0.1:5174/`. Use **Method → Import JSON** to load the companion data pack from [MAPS-OF/SEDLEC-00Q](https://github.com/MAPS-OF/SEDLEC-00Q).

The current pack preserves the 15-piece SEDLEC-00Q preset, graph-paper reference, directional hints, centroid **#03**, saved family steering, and captured arrangements. The v1 export contains **3,694** arrangement signatures.

## Portability

No Codex session, browser extension, or server-side service is required. Another agent can operate the app with Playwright, Puppeteer, Firefox remote debugging, or an ordinary browser.

The application is intentionally separate from the dynamic data corpus. The runtime is the class/deployment layer; the companion repository is the instance/data layer.

## Provenance

The original handoff request is [CARDS-OF/qadence-tessel-00q#1](https://github.com/CARDS-OF/qadence-tessel-00q/issues/1).
