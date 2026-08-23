# Wage Benchmarking - Release Bundles

Frozen, versioned handoff bundles of a public-data wage benchmark for
ABA-therapy roles across 33 U.S. markets. Every fact in these bundles was
collected from publicly posted job advertisements; the dataset contains no
non-public information.

## Getting the data

The newest wave is always at this stable URL (no account needed):

```
https://github.com/johndkos/wage-benchmarking-releases/releases/latest/download/wage-benchmarking-handoff.zip
```

Historical waves remain available under their release tags on the
[Releases page](https://github.com/johndkos/wage-benchmarking-releases/releases).

## What's in a bundle

- `INGEST.md` - complete documentation: schemas, value sets, analysis rules,
  and integrity-check instructions. Start there.
- `build_manifest.json` / `handoff_manifest.json` - sha256 hashes of every
  input, output, and bundle file. Verify your download against them.
- `workbook/` - the human-readable Excel deliverable for the wave.
- `inputs/` - the raw observation store (JSONL/JSON), byte-exact as frozen at
  the wave's close.
- `outputs/` - build outputs (display evidence, fact index, coverage).

Bundles are immutable once published; a new wave is a new release, never an
edit to an old one.
