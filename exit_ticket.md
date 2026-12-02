# DSA 4060: Week 9 Exit Ticket

1. **Weighting assumption:** Assigning `play=1`, `repeat_play=3`, and `save=5` assumes every save reflects five times more interest than a play and treats all plays equally, ignoring skip time, background listening, or autoplay.

2. **Preference vs. confidence:** For `U01`, `Track_01` has strength `2` and `Track_02` has strength `12`. Both receive `preference = 1` because positive activity occurred, but at `alpha = 20` their confidence values are `41` versus `241`. Preference records whether an interaction happened; confidence sets how strongly the model trusts that observation.

3. **Experiment (`alpha = 5` vs. `40`):** Lowering `alpha` from `20` to `5` kept the same five tracks for `U01` but moved `Track_12` from #5 to #1 and compressed scores (`0.029`-`0.046`). Raising `alpha` to `40` kept `Track_12` at #1 with wider scores (`0.162`-`0.354`) and replaced `Track_05` and `Track_09` with `Track_10` and `Track_18`.

4. **Limitation and next step:** The log is small, synthetic, and lacks timestamps or item metadata, so there are no real listening patterns or cold-start features. Next, I would evaluate on a timestamped real event log with a chronological split and add track metadata for unseen items.
