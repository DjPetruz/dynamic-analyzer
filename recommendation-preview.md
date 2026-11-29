# Compression recommendation preview

These excerpts come from the prototype’s `DynamicCore.cpp` and show two steps of the analysis. They require the surrounding analysis code and data structures.

## Decide when to suggest compression

The rule uses the spread between the 95th and 10th percentiles of active levels (`range`), the global crest factor (`crest`), and detected onsets per second (`density`).

```cpp
// SPDX-License-Identifier: GPL-3.0-or-later
// Crest alone is not evidence that percussion needs compression.
r.recommend = r.range > 6 || (r.crest > 17 && r.density < 3);
```

## Generate three suggested profiles

When compression is suggested, the prototype generates three profiles. The ratio increases with estimated severity. The threshold is based on the peak distribution, and the gain-reduction cap depends on the material and transient protection.

```cpp
// SPDX-License-Identifier: GPL-3.0-or-later
const double severity = std::clamp((r.range - 4) / 12 + (r.crest - 12) / 24, .15, 1.0);
for (int j = 0; j < 3; ++j)
{
    auto &p = r.profiles[(size_t)j];
    p.ratio = 1.0 + (0.6 + j * .55) * severity;
    p.cap = std::min(2.0 + j * 1.5, 1.0 + r.range * .23);
    if (r.material == Material::MixBus || r.material == Material::Pad)
        p.cap = std::min(p.cap, 3.0);
    if (protect && r.crest > 12)
        p.cap = std::min(p.cap, 4.0);
    p.attack = std::max(protect ? 20.0 : 5.0, baseAttack * (1.15 - j * .15));
    p.release = std::clamp(baseRelease * (1.15 - j * .12), 70.0, 500.0);
    p.threshold = std::clamp(percentile(peaks, .88 - j * .13) - 2, -55.0, -1.0);
    // Further profile calculations are omitted.
}
```
