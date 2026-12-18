# Evidex manuscript and research status

The authoritative manuscript is the December 14, 2026 Word revision sent to Dr. Udry for faculty review. Use the [October 17 public manuscript package](https://github.com/ChimdumebiNebolisa/Evidex/blob/e85f7bf630ff1e80d7968d0bb0515916efb504f3/paper/revisions/2026-10-17-final/README.md) for public access to an earlier revision. The [October 11 draft](../paper_corrected_draft/README.md) in this checkout describes the earlier paired study.

| Research record | What it supports |
|---|---|
| Current study and [frozen results](https://github.com/ChimdumebiNebolisa/Evidex/tree/3893a57e6f9addadf2b2fcd2d5a4e7251abcb677/replacement_predictor_v1/published/full3-2026-10-17) | 180,000 valid responses. The designated repetition-1 A→B comparison adds supplied evidence under the same instruction. It gives +7.59 and +10.55 percentage points, with 98 and 145 losses of correct answers for GPT-5.4 and GPT-5.4-mini. Across all matched repetitions, 186 model–record cases across 160 distinct records lost a correct answer in all three A→B pairs. |
| [Exploratory case review](https://github.com/ChimdumebiNebolisa/Evidex/blob/e85f7bf630ff1e80d7968d0bb0515916efb504f3/paper/revisions/2026-10-17-final/supplement/SUPPLEMENT.md#s3-selected-coding-assessment-results-and-review-history) | An unblinded AI assistant reviewed selected cases. A second assessment covered 230 of 416 distinct records. The coding supports examples and describes features in the selected cases. |
| Earlier behavioral study | 40,000 predictions on 10,000 FEVER records. Its +7.35 and +10.87 percentage-point changes and 226 distinct regressions describe the earlier experiment. |
| Historical Grok and Claude Stage C | Withdrawn mechanism proportions and ordering. Structured sentence extraction was defective, and the old coding rule conflated evidence use with disagreement with the FEVER label. |
| Corrected Stage C and amendment A1 | 70 required jobs produced 6,430 schema-valid judgments. The original frozen primary analysis remains incomplete under its original rules. A1 analyzed an accepted output set under a dated post-judgment amendment, with first-valid outputs as a sensitivity check. |

The [October package's S4 supplement](https://github.com/ChimdumebiNebolisa/Evidex/blob/e85f7bf630ff1e80d7968d0bb0515916efb504f3/paper/revisions/2026-10-17-final/supplement/SUPPLEMENT.md) and the [September correction audit](../corrections_v2/FINDINGS.md) document the earlier predictor and judge experiments. The [reproduction guide](../REPRODUCING.md) explains which offline checks apply to each version.

The FEVER [development file](../historical/inputs/shared_task_dev.jsonl), [balanced sample](../historical/inputs/fever_balanced_10000_v1_source.csv), [sampling provenance](../historical/inputs/sample_provenance_balanced_10000_v1.csv) and [sample validation](../historical/inputs/sample_validation_balanced_10000_v1.json) are under historical/inputs. The frozen [data provenance note](DATA_PROVENANCE.md) uses the original layout. [Supplement S5](https://github.com/ChimdumebiNebolisa/Evidex/blob/e85f7bf630ff1e80d7968d0bb0515916efb504f3/paper/revisions/2026-10-17-final/supplement/SUPPLEMENT.md#s5-official-fever-release-correspondence) documents correspondence with the official release.

## Study limitations

The current study uses a balanced binary FEVER development slice, with selected evidence supplied directly. It excludes Not Enough Info and does not measure retrieval or abstention. Accuracy measures agreement with assigned labels. Both models are GPT-5.4 variants. Three fresh requests per prompt in one collection period describe variation within those recorded answers; the descriptive intervals resample claim-text clusters with those answers held fixed. Small instruction effects do not establish equivalence.

The outcome-selected AI case review has no human validation. Its overlapping features describe the selected cases and cannot establish population prevalence, internal mechanisms or reference-label errors.

The frozen [earlier limitations](LIMITATIONS.md) and [earlier study overview](STUDY_OVERVIEW.md) describe the earlier paired study and retain the withdrawn Grok and Claude ordering as historical text. The correction audit above records its withdrawal.
