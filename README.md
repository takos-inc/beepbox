# BeepBox (Takosumi / Takoform Edge)

Online instrumental and chiptune music synthesizer and multi-track pattern sequencer powered by the Web Audio API.

This repository packages the upstream [johnnesky/beepbox](https://github.com/johnnesky/beepbox) client-side web application built from source for one-click deployment on **Takosumi** and **Takoform Edge** using a **static-only `WorkerVersion`** (`handlers = []`, zero Worker code bundles, zero WfP scripts).

## Upstream Attribution & License

- **Upstream project**: [johnnesky/beepbox](https://github.com/johnnesky/beepbox)
- **Upstream author**: John Nesky
- **License**: `MIT` (see the upstream `LICENSE` file in this repository)

## Deployment Architecture

The OpenTofu module under [`deploy/takoform-edge-v1/`](deploy/takoform-edge-v1/) provisions a pure static-asset Edge Worker using `registry.opentofu.org/takos-inc/edge` (`v1.0.1`):

- `edge_module_worker.app`
- `edge_static_asset_bundle.assets` (immutable `StaticAssetBundle/1.0.0` pinned by Git commit SHA and SHA-256 digest)
- `edge_worker_version.app` (`handlers = []`, `run_worker_first = false`, `not_found_handling = "none"`, zero Worker scripts)
- `edge_worker_deployment.app` (`weight = 10000`)
- `edge_worker_endpoint.app`

## Build Notes

Built from upstream TypeScript source via `npm install --include=dev && npm run build` (`build-synth`, `build-player`, `build-editor`). Source maps (`.map`) and App Engine deployment config (`app.yaml`) were omitted; the full editor, embedded player, offline build, and legacy `2_3`/`3_0` routes referenced by `service_worker.js` are preserved.

## Validation

```sh
cd deploy/takoform-edge-v1
tofu init -backend=false
tofu validate
```
