# Dynamic guidance for Chinese painting exploration

This repository contains five sets of research materials. The session files contain constructed test cases only. No participant responses, individual browsing histories or museum images are distributed.

| Directory | Contents | Study reference |
|---|---|---|
| [01_constructed_sessions](01_constructed_sessions/) | 2,000 test inputs in UTF-8 JSON Lines | Table 8 |
| [02_ablation_results](02_ablation_results/) | 10,000 decisions and five summary rows | Table 12 |
| [03_region_matching](03_region_matching/) | Offline ranking statistics for the 28,405-case evaluation | Tables 8, 11 and S7 |
| [04_model_parameters](04_model_parameters/) | Input transformations, 15 fuzzy rules, relationship weights, event increments and S4 checks | Table 2 and Tables S3–S6 |
| [05_questionnaire](05_questionnaire/) | Study items, SUS wording and [scoring](05_questionnaire/scoring.md) | Tables S1–S2 |

## Reading the constructed sessions

Each line of sessions.jsonl contains one scenario. The design crosses four age groups, five construction targets, four cue conditions and 25 seeds per cell. Join the files by scenario_id. Use expected_card_type as the reference after scenario construction. In particular, construction_target_card can differ from that reference. The behavior_payload stores the supplied summaries separately from the event list. Preserve missing fields when reading the records.

| Stored candidate | Analysis code | Target depth |
|---|---|---|
| observation | O | S1 |
| realism_detail | D | S2 |
| emotion_theme | T | S3 |
| style_culture | S | S4 |
| comparison | C | S4 |

The stage numbers denote scaffolding depth. Historical field names diagnostic_stage and diagnostic_confidence represent depth context and its strength. These cases test rule responses under designed conditions. They contain no assessment of individual ability.

## Reproducing the comparisons

In decisions.csv, group by variant. Compare selected_candidate with expected_candidate for exact agreement. Count absolute target-depth differences of at most one for depth agreement. Divide both counts by 2,000. The full strategy matches 1,783 candidates and 1,983 target depths under these criteria. Depth refers to the reviewed target before card retrieval.

The four variants remove behavioral summaries (without_behavior), graph and cross-work cues (without_kg), depth context (without_diagnostic) or S4 review (without_stage4_gate). Each uses the same cases as full. In each variant, sum s4_permitted among block cases (500) and pass cases (600) separately. Count selected_target_depth equal to 4 among pass cases for the last column. The other 900 cases have no prescribed eligibility outcome.

## Reading the region statistics

The overall rows refer to the same 28,405 cases across 1,026 images. Top-1 counts first-ranked targets and top-3 counts targets among the first three. The geometric baseline and specific-object-first ranking use identical targets. Divide hits by cases for rates. Delta is the priority rate minus the geometric rate, computed before rounding. Multiply by 100 for percentage points. Low and high give 95% percentile limits from 2,000 paired image-level bootstrap samples (NumPy default_rng seed 20260919). Blank cells indicate contrasts or intervals omitted from the paper.

Subsets overlap. The 5,670 small targets cover bridges, boats, figures, seals, inscriptions and colophons occupying at most 0.5% of the image. The post hoc subset of 3,156 cases on 439 images requires a competing mountain or water region at least ten times as large with a bounding box containing the selection center.

Read the [model configuration](04_model_parameters/README.md) before interpreting the rule scores.
