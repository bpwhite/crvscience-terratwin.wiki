# TerraTwin — Architecture, Modules & Validation

**Version**: `2.5.0`  
**Repository**: `crvscience-terratwin`

## Source Modules (`src/`)
- `src/coastlines.rs`
- `src/colormaps.rs`
- `src/db.rs`
- `src/gui.rs`
- `src/ingest.rs`
- `src/interp.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/physics.rs`
- `src/schema.rs`
- `src/worker.rs`

## Test Suites (`tests/`)
- `tests/headless_validation.rs`
- `tests/r1_r2_regression.rs`
- `tests/simulation_pipeline.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/terratwin-coupled-climate-ssp.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
