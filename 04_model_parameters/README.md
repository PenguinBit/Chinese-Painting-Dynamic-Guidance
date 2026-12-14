# KG-FSAM configuration

## Initial distribution and update

Age codes 1–4 correspond to 6–8, 9–12, 13–17 and 18+ years. Preferred help and explanatory detail each take values 1, 2.5 or 3.5. With preferences, set d = 0.4 × help + 0.4 × detail + 0.2 × age code. Normalize max(0.05, 1 − 0.55 × |k − d|) across depths k = 1 through 4. For the preference depth, round d to the nearest integer, bound to 1–4 and provisionally replace 4 with 3. Content preference ranks categories separately. Without preferences normalize weights 0.18 for the age code, 0.08 at distance one and 0.02 otherwise.

Use event_increments.csv after updating counts. Add every applicable row. Time bands and ordinary versus evidence-related regions are mutually exclusive within their respective branches. Intervals are between consecutive logged events. For relation strength r, u = min(.08,.12r), v = min(.05,.08r) and z = min(.04,.08r). Missing zoom magnification defaults to 100%. Repeated region identifiers count as revisits. Unlisted events add zero.

Normalize the four cumulative increments after adding .02 to each. Blend this distribution with the initial distribution using behavioral weight zero for no events, otherwise min(ceiling, .08 + .045n) multiplied by .45 for fewer than three events and 1 thereafter. The ceiling is .42 with preferences and .68 otherwise. Preference changes reset the prior and preserve accumulated behavior.

Concentration is the largest fused weight plus its lead over the second largest, capped at 1. Hold the initial depth for fewer than three events or concentration below .40 with preferences or .36 otherwise. Else use the leading depth, limiting change to one level. Age initialization allows two levels after at least eight events with concentration at least .50.

## Scoring

Use inputs.csv for the summary transformations. Bound inputs to [0,1]. The age input A differs from the age code above. For P use mapped preference depth times .68 or mapped reviewed session depth times concentration under age initialization. Cap the latter concentration at .34 before three events. The zero-strength convention in inputs.csv applies to the scorer input. If zoom or revisit counts are missing, assign 1 when the respective detail indicator reaches .65 or revisit proportion reaches .50.

In relationships.csv, J is Jaccard similarity. Add each component at most once and cap the score at 1. Identical works or missing identifiers yield 0. Take the largest of the mean positive score, maximum score and current pair score, using 0 for missing values. Apply the readiness floor in inputs.csv when the session artwork criterion in eligibility.csv holds.

Use trapezoidal memberships L (0, 0, .25, .50), M (.25, .45, .58, .78) and H (.55, .78, 1, 1). F indicates a source or style chain and B an artist or dynasty relation. The indicator is 1 for true and 0 otherwise. C and D inside functions are input symbols. The candidate column uses the five labels in the repository overview.

Start all scores at zero. In rules.csv order, add weight times firing strength to the indicated score and floor at zero after each update. Rule 15 adds .20 only if all scores are zero. The defaults in age order are O, D, T and T. Break ties in order O, D, T, S, C.

## Eligibility and fallback

Count each row of eligibility.csv at most once per check. Session S4 retention requires at least three points, five events and concentration of at least .48. The current plan permits S4 when either point total reaches three or the input carries the deep-ready flag. Detail readiness follows an existing flag, a detail indicator of at least .65, two zooms or one detail-mode entry. A correct answer to an evidence question sets the corresponding flag.

Eligible C requires a switch, related pair, recurring relation node or equivalent cross-work cue. Otherwise use S. Both map to the same S4 card for a region and age group. If S or C leads without eligibility, choose T/S3 for detail readiness, a zoom, a revisit, H(D) above zero or M(R) above zero. Otherwise choose D/S2.
