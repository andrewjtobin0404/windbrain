# A design for a personal score, written by another assistant

The owner asked another assistant how a windsurfing forecast app might make its day score personal, and pasted the answer to the builder on Dec. 26, 2026 as "rough suggestions". It is given here whole and unchanged, below the line.

**It is material to test, not to follow.** None of its figures came with a source. Job P asks you to find what published sources say on each point and to set the two side by side. Do not treat its structure, its numbers or its closing question as instructions.

---

The strongest architecture for your app is a **two-layer hybrid model** rather than choosing strictly between user-selected categories and equipment input:

1. **Equipment sets the personal Wind Power Window** (can this specific rider plane, foil, waterstart, or hold power on the gear they actually own?).
2. **Style × Fin/Foil sets the Environmental Quality Rules** (given rideable wind, do the gusts, wind angle, waves, chop, and water depth actually make a good session for what they want to do?).

Relying on categories alone misses rider weight and quiver limits—a 16-knot day is prime `Freeride + Fin` on paper, yet unrideable for an 85 kg user whose largest setup is a 95 L board and 5.4 m² sail. Relying on equipment alone has the opposite blind spot: knowing a user owns a 95 L board and a 4.8 m² 4-batten sail does not tell you whether they want **butter-flat water for freestyle tricks** or **1.5 m coastal ramps for bump-and-jump and wave riding**.

---

### 1. Recommended Adjustments to Your Category Matrix

Your proposed `4 Styles × 2 Fin Types` matrix is very close to ideal, with three practical refinements that prevent bad day scores:

* **Split `Freestyle` out of `Free` (or add a "Flat-Water Freestyle" sub-toggle):** Above 18 knots, `Freeride / Bump & Jump` and `Freestyle` diverge sharply on water state. General freeriders enjoy moderate coastal chop and wind-swell ramps, whereas chop above 40–50 cm ruins sliding and aerial freestyle maneuvers. Giving users five style pills (**Freeride**, **Freestyle**, **Freerace**, **Race**, **Wave**) keeps every water-state curve coherent while remaining quick to tap. *(Note: High-wind "Bump & Jump / Freewave" days are naturally covered either by `Freeride` in moderate chop or when a user selects both `Freeride` and `Wave`.)*
* **Store profiles as `(Style + Fin Type)` pairs rather than independent lists:** If a user checks styles `[Freeride, Wave]` and fin types `[Standard, Foil]` independently, a naive cross-product assumes they also want `Wave + Foil`. Taking a hydrofoil into shallow, pitching beachbreak in 10 knots is hazardous; `Wave + Foil` ("Swell Foiling") requires unbroken rolling swell and deep-water entry. Let users toggle `Fin` and/or `Foil` per style (or treat `Wave + Foil` as an explicit opt-in).
* **Keep `Wave` as one user-facing button, split into two backend branches:** Wave riders rarely want to configure "Down-the-Line" vs. "Onshore" in settings—they ride whichever shows up. Behind a single `Wave + Fin` selection, run both a **Clean Groundswell (Cross / Cross-Off)** scorer and a **Power Wave (Cross-On / Onshore)** scorer, then take the higher of the two scores for each forecast window.

---

### 2. App Scoring Matrix: `Style × Fin Type` Forecast Rules

*Baseline assumptions: Wind windows below represent fallback defaults for an ~75–85 kg rider with standard discipline gear when no quiver is entered (thresholds typically shift by roughly 1.5–2.5 knots per 10 kg of rider weight and vary with local currents and fetch). Once a user enters gear, replace Column 2 with their calculated Quiver Wind Window.*

| Profile (`Style × Setup`) | Fallback Sweet-Spot Wind *(Playable Range)* | Lull Floor & Gust Spread Logic | Wind Angle Scoring *(vs. Shoreline)* | Wave, Period & Chop Scoring | Spot Gatekeepers *(Hard Multipliers)* |
| --- | --- | --- | --- | --- | --- |
| **Freeride + Fin** *(Cruising & Bump/Jump)* | **15–24 kn** *(12–28 kn)* | **Forgiving lull floor; penalize violent gusts.** Sub-planing lulls are manageable on 0-cam gear, though gust spreads over ~10 kn pull draft aft when powered. | **Peak:** Side-shore to cross-onshore. **Penalize:** Dead onshore (shorebreak) or straight offshore (safety). | **Peak:** Flat water up to ~1.2 m organized wind-chop. **Penalize:** Breaking surf over ~1.5 m. | Penalize heavy shorebreak; penalize offshore wind at open-coast spots without lee shore. |
| **Freeride + Foil** *(Freefoil)* | **10–17 kn** *(8–21 kn)* | **High lull bridging; sensitive to sharp gusts.** Mid-aspect wings glide across 7–8 kn lulls; penalize gust spreads over ~8 kn above 18 kn mean wind. | **Peak:** Side-shore to broad cross-onshore. Any clean direction in sheltered bays. | **Peak:** Flat water to small chop or gentle rolling swell (under ~1 m). **Penalize:** Steep, short-period breaking chop. | **Depth gate:** Require navigable depth (typically over ~1.3 m) and minimal shorebreak or heavy seaweed. |
| **Freestyle + Fin** *(Flat-Water Tricks)* | **16–26 kn** *(14–30 kn)* | **Moderate lull floor; penalize shifty gusts.** Needs reliable planing speed for pop; rapid directional shifts spoil ducked/backwinded moves. | **Peak:** Side-shore, or offshore inside shallow flat-water lagoons/sandbars. | **Peak:** Butter-flat water (chop under ~0.3 m) or uniform micro-ramps. **Heavy penalty:** Chaotic chop over ~0.6 m. | Strongly boost sheltered lagoons, lee sandbars, and short-fetch bays; penalize exposed open-ocean fetch. |
| **Freerace + Fin** *(Fast Blasting)* | **13–26 kn** *(11–30 kn)* | **High gust ceiling; moderate lull penalty.** 0–3 cam rigs convert gusts into speed, though frequent drops below ~11–12 kn tire the rider. | **Peak:** Side-shore to slightly cross-onshore (long, uninterrupted beam reaches). | **Peak:** Flat water to ~1 m organized chop or open swell. **Penalize:** Steep cross-chop or breaking surf zones. | Favor spots with long fetch reaches; penalize heavy shorebreak. |
| **Freerace + Foil** *(Fast Foil Cruising)* | **9–20 kn** *(7–24 kn)* | **High lull bridging; moderate gust ceiling.** Cambered or stiff 6–7 batten sails lock lift forward across gusts better than soft freefoil rigs. | **Peak:** Side-shore to cross-onshore with room for wide upwind/downwind angles. | **Peak:** Flat water to rolling open-water swell. **Penalize:** Steep short-period wind-sea above ~20 kn (breach risk). | **Depth gate:** Deep launch/runout (over ~1.4 m) and low shorebreak. |
| **Race + Fin** *(Slalom / Speed)* | **15–32 kn** *(11–38+ kn)* | **Strict lull floor; elite gust ceiling.** Heavy penalty if lulls dip below planing (~12 kn); minimal gust penalty while gusts stay inside smallest sail range. | **Peak:** Side-shore (slalom reaches) or ~120°–135° broad offshore on sheltered speed strips. | **Peak:** Flat speed strips or clean rolling swell. **Penalize:** Chaotic multi-directional chop and breaking waves. | Penalize breaking surf zones and short, constricted bays. |
| **Race + Foil** *(Course / Foil Slalom)* | **8–23 kn** *(6–30+ kn)* | **High lull bridging; penalize turbulent high-wind gusts.** High-aspect wings sustain flight in 6 kn lulls; turbulent 25+ kn gusts in chop risk ventilation. | **Peak:** Unobstructed open-water wind (true upwind/downwind VMG courses). | **Peak:** Flat water to long-period swell. **Heavy penalty:** Steep breaking wind-chop above ~22–25 kn. | **Depth gate:** Deep water (often ~1.5 m+ for 95–105 cm masts) and clean launch free of shorebreak. |
| **Wave + Fin** *(Branch A: Clean / DTL)* | **12–24 kn** *(9–30 kn)* | **High gust/lull tolerance.** Offshore wind shadows near shore are acceptable when swell period and channels let riders clear the impact zone. | **Peak:** Side-shore to side-offshore (10°–45° off). **Reject:** Onshore angles in this branch. | **Peak:** Breaking groundswell ~1–3.5+ m with **period of at least 9–10 s**. **Reject:** Flat water (waves under ~0.7 m). | **Wave gate:** Score drops near zero without breaking waves. **Float check:** Under 14 kn requires sufficient board volume. |
| **Wave + Fin** *(Branch B: Power / Onshore)* | **20–34 kn** *(17–42 kn)* | **Steady floor preferred.** Deep lulls in onshore whitewater stall riders inside the break and prevent planing upwind past sets. | **Peak:** Side-onshore to cross-shore. **Moderate:** Nearly onshore if wind exceeds ~22 kn. | **Peak:** Wind-swell or surf ~0.8–3+ m at **6–11 s period** (ramps + wave faces). **Reject:** Flat water (under ~0.6 m). | **Wave gate:** Requires rideable breaking waves or steep coastal ramps. |
| **Wave + Foil** *(Rolling Swell Foiling)* | **9–18 kn** *(7–22 kn)* | **High lull tolerance.** Once up, riders unhook or depower and glide on unbroken swell energy alone. | **Peak:** Side-shore to cross-onshore aligned with swell travel. | **Peak:** Unbroken rolling swell ~0.8–2.5 m at **8+ s period**. **Heavy penalty:** Shallow pitching barrels/whitewater. | **Safety gate:** Deep-water channel launch and non-dumping outer swell; heavily penalize shallow reef/shorebreak. |

---

### 3. Connecting Existing Equipment Data to the Scorer

Because your app already collects user equipment, you can use that data in three high-value ways without forcing tedious setup:

#### A. Zero-Friction Profile Suggestions

Infer default `Style × Fin Type` chips from what the user has already logged, while letting them toggle overrides:

* **Hydrofoil present in quiver** → Enable `Foil` on `Freeride`, `Freerace`, or `Race` (matched by front-wing aspect/area or board width).
* **0-cam sails (5–6 battens) + 105–145 L board** → Suggest `Freeride + Fin`.
* **4-batten flat sails + 90–105 L freestyle hull / sub-20 cm fin** → Suggest `Freestyle + Fin`.
* **6–7 batten or 1–3 cam sails + 105–135 L freerace hull** → Suggest `Freerace + Fin`.
* **3–4 cam wide-sleeve sails + slalom boards** → Suggest `Race + Fin` (or `Race + Foil` if paired with race foil gear).
* **3–5 batten wave/freewave sails (under ~5.8 m²) + 70–105 L multi-fin or freewave board** → Suggest `Wave + Fin` (plus `Freeride + Fin` for bump-and-jump days).

#### B. Personalizing Wind Thresholds via Aerodynamic Scaling

For fin windsurfing, aerodynamic drive scales roughly with $\text{Sail Area} \times V^2$, while planing resistance and righting moment scale with rider weight ($M_{\text{rider}}$ in kg). That yields a clean physical scaling curve for each sail ($A_{\text{sail}}$ in m²) in the user's quiver:

$$V_{\text{knots}} \approx \sqrt{K \cdot \frac{M_{\text{rider}}}{A_{\text{sail}}}}$$

* **Minimum Passive Planing ($K_{\text{min}}$):** Typically around `15–17` for efficient slalom/freerace hulls and cambered sails, `18–20` for freeride/freestyle setups, and `20–22` for higher-rocker wave boards. *(Example: an 80 kg rider on a 7.8 m² freerace rig gives $\sqrt{16 \times 80 / 7.8} \approx 12.8\text{ kn}$; on a 4.5 m² wave sail gives $\sqrt{21 \times 80 / 4.5} \approx 19.3\text{ kn}$.)*
* **Upper Sweet-Spot Ceiling ($K_{\text{max}}$):** Typically around `42–46` for camless freeride/freestyle sails, `46–50` for wave/freerace sails, and `50–56` for 3–4 cam race sails.
* **The "Sinker" Volume Check (Crucial Edge Case):** Compare the user's largest board volume ($L_{\text{max}}$) against $M_{\text{rider}}$:
* If $L_{\text{max}}$ is under $M_{\text{rider}} + 5$ (a sinker board that cannot easily uphaul or slog), clamp their fin minimum wind floor to **at least ~15–16 knots** (reliable waterstart pressure)—and disable sub-15-knot `Float & Ride` DTL wave scoring, which generally requires $L_{\text{max}}$ around $M_{\text{rider}} + 10$ or more to slog out through lulls.


* **Foil Takeoff Floor:** Scale takeoff wind from $M_{\text{rider}}$, largest foil-compatible sail, and front-wing surface area (e.g., ~1500–2000 cm² recreational wings typically lift an 80 kg rider around `8–10 kn` with a 6.0–7.0 m² sail; ~700–950 cm² high-aspect slalom wings typically lift around `9–12 kn` with a 7.0–8.5 m² cambered foil sail, or `6–8 kn` on ~9.0 m² course gear).
* **Quiver Gap Alerts:** Evaluate each sail individually rather than only checking `[smallest_sail, largest_sail]`. If a rider owns a `7.5 m²` and a `4.7 m²` with no `5.8 m²` in between, your app can dip the score slightly at 20–22 knots and show a genuinely smart callout: *"21 kn falls between your 7.5 m² (overpowered) and 4.7 m² (underpowered)."*

---

### 4. Blueprint for the Day-Scoring Engine (0–100 Scale)

To prevent a great light-wind foil morning and a weak wave afternoon from averaging out into a mediocre 50/100, **score each active `(Style, Fin Type)` profile per hourly block, find the best contiguous 2–3 hour daylight window for each profile, and surface the highest-scoring profile as the headline score** (while displaying secondary badges for the user's other active styles).

Below is an illustrative scoring structure using gated multipliers so fatal blockers (like flat water for `Wave` or shallow shorebreak for `Foil`) pull the score toward zero instead of merely subtracting 20 points:

```python
# Illustrative hourly score pipeline for one (style, fin_type) profile
def score_hour(forecast, spot, profile, user_quiver=None, rider_kg=80):
    # 1. Hard/Soft Gatekeepers (0.0 to 1.0 multipliers)
    # Blocks impossible sessions: e.g., Wave without waves, Foil in shallow shorebreak,
    # or open-sea offshore wind without rescue/lee shelter.
    gate = compute_spot_and_safety_gate(forecast, spot, profile)
    if gate == 0.0:
        return 0, None

    # 2. Wind Power & Best Gear Match (0 to 100)
    # Uses personal quiver envelope if logged (checking each board+sail+fin/foil combo),
    # otherwise falls back to profile default wind curve scaled by rider_kg.
    power_score, best_rig = score_wind_power(
        mean_kn=forecast.wind_kn,
        lull_kn=forecast.lull_kn,
        gust_kn=forecast.gust_kn,
        profile=profile,
        quiver=user_quiver,
        rider_kg=rider_kg,
    )

    # 3. Steadiness Fit (0 to 100) — asymmetric for Lulls vs. Gusts
    # - Cambered / Race / Freerace: heavy penalty if lull_kn < planing_maintenance_kn;
    #   light penalty on gust_kn unless gust_kn > best_rig.max_control_kn.
    # - Camless Freeride / Freefoil: lighter lull penalty; heavier penalty when
    #   (gust_kn - mean_kn) exceeds ~8-10 kn while already fully powered.
    steadiness_score = score_lull_and_gust_asymmetry(forecast, profile, best_rig)

    # 4. Water State & Wind Angle Fit (0 to 100)
    # Evaluates wave height, wave period (or fetch-based chop estimate), and
    # wind angle relative to spot shoreline orientation.
    # For Wave + Fin, returns max(dtl_branch_score, onshore_branch_score).
    environment_score = score_water_and_angle(forecast, spot, profile)

    # 5. Weighted Combination * Gatekeeper
    # Illustrative baseline weights (tune per discipline — e.g., Wave weights
    # environment higher; Race/Freerace weights wind power + steadiness higher)
    w_power, w_steady, w_env = profile.weights  # e.g., (45, 25, 30) or (30, 15, 55) for Wave
    raw_score = (
        w_power * power_score
        + w_steady * steadiness_score
        + w_env * environment_score
    ) / 100.0

    final_score = round(gate * raw_score)
    return final_score, best_rig

```

#### Suggested Discipline Weighting Balance *(Illustrative Starting Baselines)*

* **Freeride / Freerace (`Fin` or `Foil`):** ~`45%` Wind Power Fit, `25%` Steadiness, `30%` Water State & Angle.
* **Race (`Fin` or `Foil`):** ~`45%` Wind Power Fit, `35%` Steadiness (especially lull floor), `20%` Water State & Angle.
* **Freestyle (`Fin`):** ~`40%` Wind Power Fit, `20%` Steadiness, `40%` Water State & Angle (flat-water sensitivity dominates).
* **Wave (`Fin` or `Foil`):** ~`30%` Wind Power Fit, `15%` Steadiness, `55%` Wave Height, Period & Wind Angle.

What equipment fields (such as board volume/type, sail size/cams, foil wing area, or rider weight) and marine forecast variables (mean/gust wind only, or swell height and period too) does your app currently store so we can lock down the exact scoring formulas against your schema?
