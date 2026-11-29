# Dynamic Analyzer

**Status: Prototype in development**

I’m developing Dynamic Analyzer, an audio plugin for macOS (AU and VST3) that analyzes the dynamics of a track and suggests starting settings for compression.

The workflow is designed to let you analyze a track, review suggested settings, apply a profile, and compare the original and compressed signals at a similar perceived loudness.

The prototype uses signal measurements and rules to decide when to suggest compression. It uses the active level range, crest factor, and onset density to make that decision, then derives thresholds from the peak distribution and caps the suggested gain reduction.

[See the C++ excerpts and how they fit together](recommendation-preview.md).

My next step is to try the workflow in Logic Pro on real audio and document how the suggested settings affect the sound.

The code excerpts retain the original project’s GPL-3.0-or-later license. See [LICENSE](LICENSE).
