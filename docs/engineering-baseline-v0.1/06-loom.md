# 06 — Loom and environmental instrumentation

(D) Conditions of the ambiance are recorded on loom cards and inform the great Loom's weaving of the second skin. Household looms and punchcards provide legible physical interfaces. The village reads light, shadows and rainbows as environmental cues.

(A) Prototype a sensor-to-card-to-panel workflow: calibrated sensors → timestamped observations → human review → loom card → approved weave recipe → panel coupon → measured response. Retain raw measurements and units separately from the pattern. Record calibration, sensor location, uncertainty, missing data and provenance. A checksum detects accidental changes; it does not establish authenticity or physical truth.

Suggested record fields (not a replacement for existing loom grammar): observation ID, time-from, zone, sensor ID, quantity, value, unit, quality flag, recipe ID, operator approval, panel test results. Keep personal information out of publicly visible weave patterns.

(T) Reconcile grid dimensions, checksum algorithm and shuttle serialization with current repo before implementing; earlier design discussions used multiple versions. Test optical transmittance, air permeability, water penetration, UV ageing, fire performance, tensile strength and attachment failure. No automatic safety-critical changes from unvalidated sensor readings. Manual override and rollback required. Compare predicted and measured light/temperature response; rainbows alone cannot quantify air quality.
