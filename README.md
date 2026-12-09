# Río Grande Guidance

GPS field guidance PWA — AB lines & curved passes, lightbar, coverage painting, field boundaries, job summaries, KML export. English/Español.

**Live:** https://zerocrash123.github.io

All data stays on the device. Phone GPS ≈ 3–5 m; pair an external RTK receiver for planting-grade accuracy.

## How the position is worked out (v2.5)

Everything is in `index.html`.

- **Source.** The browser's Geolocation API with high accuracy on, which is the phone's own satellite receiver. Fixes arrive about once a second.
- **Filter** (`GPS filter` section). When the phone reports speed and course, a Kalman filter weights each fix by the accuracy the phone reports and lets the Doppler speed/course carry the track between fixes. Phones that report no speed/course get the plain smoothing used up to v2.3. Fixes that jump further than the filter can explain are skipped; three in a row re-anchor it.
- **Between fixes** (`GPS mode` section). A 10 Hz tick carries the position forward on the measured velocity and eases corrections in, so the lightbar shows where the machine is now.
- **Signal quality.** Worse than ±10 m shows amber, worse than ±30 m red (coverage, recording and A/B marking wait), 3.5 s without a fix shows "no GPS". Network-grade fixes (worse than ±100 m) are never used.
- **Map maths.** A local WGS84 projection around the first good fix. Saved fields keep the v2.3 storage format, so any version opens any save.
- **Hectares.** "Worked ha" counts each 0.5 m cell of ground once; "est. applied" uses the gross figure, overlaps included.

The filter cannot make the phone's GPS chip more accurate. It removes fix-to-fix twitch, lag and bad jumps; the slow drift of phone GPS (a metre or two over tens of minutes) stays.

### Tuning

The constants are `GF` (filter) and `GPS_Q` (quality thresholds, blending) in `index.html`. The ones that matter most:

| Constant | Meaning | Raise it to… |
|---|---|---|
| `GF.POS_K` | position noise as a share of the reported accuracy | steady the track more (slower to recover after a sharp turn) |
| `GF.SIG_V` | trust in the phone's speed/course, m/s | lean more on positions if the phone's speed readings lag or are noisy |
| `GF.GATE` | how big a jump is still accepted | accept bigger jumps |

The values were set against simulated phone noise, not a recording from the tractor's phone. To tune them to a real phone, use **Menu → GPS test log** during a drive, export the CSV and replay it through the filter.
