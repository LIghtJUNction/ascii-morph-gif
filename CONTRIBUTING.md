# Contributing to ASCII Morph GIF

Welcome! Contributions in English or Chinese are welcome. Improve the reusable skill and the standalone renderer together when their public behavior changes.

## Reproduce locally

Use Python 3.10+, an isolated virtual environment, and a monospace TrueType font.

```sh
python3 -m venv .venv
.venv/bin/pip install -r skills/ascii-morph-gif/scripts/requirements.txt
.venv/bin/python skills/ascii-morph-gif/scripts/render.py --help
.venv/bin/python skills/ascii-morph-gif/scripts/render.py --preset coffee-galaxy --output output/coffee-galaxy.gif --html
```

For renderer changes, inspect the actual before/after PNGs, looping GIF and offline HTML. Check frame count, dimensions, duration, reduced-motion behavior, and character legibility; compare the same seed and font. Use a small synthetic monochrome mask for new shape logic. Keep output files outside Git unless the change explicitly replaces a deliberate, redistributable example.

## Review evidence

Describe the input/preset, exact render options, expected effect and actual result. Keep the artwork free of titles, logos, URLs and watermarks. The skill must remain self-contained; update the relevant reference and agent metadata when the entry contract changes. Use licensed or original masks and fonts, preserving notices. No external image generation or publication is required to test the renderer.


## Contribution workflow

Search existing issues and PRs, then submit a focused branch from the default branch. Use the account's shared issue and pull-request templates. Describe the intended change, a practical reproduction, actual checks and what remains unverified. Security-sensitive details should go through a private vulnerability-reporting channel if enabled or directly to a maintainer privately. Keep credentials, personal content and unrelated changes out of the patch.

Contributions must be yours to submit, compatible with the existing [MIT license](LICENSE), and preserve applicable notices. Human and AI-assisted changes use the same evidence and review standard.
