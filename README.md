# Evidex

Evidex measures how adding FEVER-designated evidence changes fact-verification answers. The current study records 180,000 valid responses across 10,000 balanced FEVER development records, two GPT-5.4 variants, three prompt conditions and three fresh requests per condition.

**Manuscript status.** The December 14, 2026 revision, *Adding Evidence Raised Large Language Models' Accuracy and Reversed Some Correct Answers on a Fact-Checking Benchmark*, by Chimdumebi Mitchell Nebolisa and Jessica Udry, is under faculty review. The [October 17 public manuscript package](https://github.com/ChimdumebiNebolisa/Evidex/blob/e85f7bf630ff1e80d7968d0bb0515916efb504f3/paper/revisions/2026-10-17-final/README.md) contains the earlier Word, PDF, LaTeX and S1–S5 supplements. See [current status](docs/CURRENT_STATUS.md) for the version history.

At repetition 1, adding evidence raised GPT-5.4 accuracy from 88.58% to 96.17% and GPT-5.4-mini accuracy from 84.90% to 95.45%. It also produced 98 and 145 losses of correct answers, respectively. Across three matched requests, losses recurred in every evidence comparison in 186 model–record cases across 160 distinct records. These are matches to fixed benchmark labels. See the [frozen October results bundle](https://github.com/ChimdumebiNebolisa/Evidex/tree/3893a57e6f9addadf2b2fcd2d5a4e7251abcb677/replacement_predictor_v1/published/full3-2026-10-17) for denominators and uncertainty.

## Repository map

```mermaid
flowchart LR
  subgraph prior["Earlier paired study and correction"]
    paper["paper_corrected_draft/<br/>October 11 draft"]
    corr["corrections_v2/<br/>repaired Stage C, amendment, analyses"]
    ana["analysis_v2/<br/>paired behavioral and NLI analysis"]
  end

  subgraph record["Frozen research record"]
    silver["silver_adjudication_v1/<br/>historical Stage A/B judges"]
    hist["historical/<br/>inputs, experiment runs, original pipeline, old paper"]
  end

  subgraph support["Verification and documentation"]
    tools["tools/<br/>layout verifier, frozen-commit runner"]
    scripts["scripts/<br/>headline verifier, test runner"]
    docs["docs/<br/>status, protocol, migration record"]
  end

  hist -->|"40,000 predictions"| ana
  silver -->|"retained Stage A/B judgments"| corr
  corr -->|"amended results tables"| paper
  ana -->|"figures"| paper
  hist -->|"accuracy table, bibliography"| paper
  tools -.->|"checks relocated files"| hist
  tools -.->|"runs frozen commands at 33121b7"| corr
  scripts -.->|"verifies historical headlines"| hist
```

## Directory guide

| Directory | Contents |
|---|---|
| `paper_corrected_draft/` | October 11 draft, generated tables and figures |
| `corrections_v2/` | Evidence repair, fixed packets, accepted Stage C outputs, amendment and analyses |
| `analysis_v2/` | Paired behavioral analysis and NLI diagnostics |
| `silver_adjudication_v1/` | Historical judge panels, including withdrawn mechanism estimates |
| `historical/inputs/` | FEVER sample and provenance files |
| `historical/experiment/` | Earlier 10,000-claim experiment runs and predictions |
| `historical/behavioral_results/` | Original summary tables and error cases |
| `historical/pilot/` | Earlier 1,000-claim and pilot artifacts |
| `historical/pipeline/` | Original behavior-study scripts, preserved byte-for-byte |
| `historical/parallel_shards_balanced_10000_v1/` | Result and run files from the four parallel shards of the 10,000-claim experiment's remaining claims |
| `historical/paper/` and `historical/archive_old_pipeline/` | Superseded manuscript and older pipeline |
| `docs/` | Current status, technical notes and historical documents |
| `tools/` | Layout verifier and frozen-commit runner |
| `scripts/` | Headline verifier, test runner and repository inventory |

The root was organized after the scientific record was frozen. The original artifact tag `evidex-artifact-v1` and pre-layout correction commit `33121b7` remain unchanged. [The migration record](docs/post_judgment/LAYOUT_MIGRATION_2026-09-28.md) explains how relocated bytes and old commands are checked. The map above describes the earlier study files in this checkout. The pinned October links lead to the three-condition study used in the December manuscript.

## Check the earlier study record

```bash
python tools/verify_layout.py
python tools/run_frozen.py -- python corrections_v2/verify_outputs.py
python tools/run_frozen.py -- python scripts/verify_all_headlines.py
python paper_corrected_draft/check_draft.py
```

The original correction programs refer to old root paths. Run them through `tools/run_frozen.py`, which checks this layout, creates a temporary checkout of the unchanged pre-layout commit, runs the command there, and removes that checkout. See [REPRODUCING.md](REPRODUCING.md) for the full verification sequence and its limits.

The corrected adjudication is post hoc. It uses a dated amendment to select accepted Stage C outputs; the frozen protocol's original primary status remains incomplete. See [current status](docs/CURRENT_STATUS.md) before citing a result. FEVER/Wikipedia data retain their third-party terms; the MIT license covers project code only.
