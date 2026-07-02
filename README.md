# Supertonic 3 Core ML T320 Int8

Readible runtime bundle for Supertonic 3 Core ML synthesis.

- `TextEncoder.mlmodelc` and `DurationPredictor.mlmodelc` are rebuilt for a fixed
  text length of 320.
- `VectorEstimator_int8.mlmodelc`, `Vocoder.mlmodelc`, `tts.json`,
  `unicode_indexer.json`, and `voice_styles/*.json` come from the production
  Core ML runtime bundle.
- `supertonic_manifest.json` is consumed by the Readible app model downloader.

This repository is intended to be downloaded by the Readible iOS app through
raw GitHub URLs.
