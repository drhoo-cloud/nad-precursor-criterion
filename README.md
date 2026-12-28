# NAD⁺ precursor pharmacology: entry enzymes, route, and a quantitative criterion — analysis code and audit record

Analysis code, literature-audit record and trial extraction for the review manuscript

> **NAD⁺ precursors depend on metabolic branch, route and tissue state, not dose: a quantitative criterion from NAMPT feedback and sirtuin product inhibition**
> Sun Z\*, Nguyen TTM\*, Kim J-W, Wang X, Shin MK, Yin C, Yim S-V, Yi T-H
> \* joint first authors
> Kyung Hee University, Republic of Korea, and Hubei University of Chinese Medicine, China

This repository is the deposited record cited by that manuscript. It reproduces every
calculated value in the paper, carries the full coding record of the literature
audit behind Supplementary Table S3, and generates Figures 1, 3 and 4.

No new experimental data were generated. Every input is taken from the published
sources cited in the manuscript and is listed in Table 1, in Supplementary Tables
B.1, B.2 and C.1, and in the CSV files under `data/`.

## What this archive is, for the Biomedicine & Pharmacotherapy submission

The derivation, the parameter table reported to the STRENDA standard, the sensitivity sweep and the
branch-assignment table are given as **Supplementary Appendices A to C** of the article, with the audit
counts as Supplementary Table S3; the code, the audit record and the trial extraction are deposited here. The article cites this archive as *the deposited record*.

`DEPOSIT_MAP.md` maps every one of those references to the file that answers it. Start there.

## What the model says

Two terms. A **gain** bounded above by the resting concentration, and a
**penalty** with no lower bound:

```
A/A0 = G(N) · P(M)

G(N) = [N/(K_S+N)] / [N0/(K_S+N0)]        gain, relative to the resting state
P(M) = (1 + M0/K_i) / (1 + M/K_i)         penalty, relative to the resting state
```

from which follow the three quantities of §5.2:

```
G_max      = (K_S+N0)/N0                  the ceiling the tissue sets
M*         solves  G_max = (K_i+M*)/(K_i+M0)    above it, nothing restores baseline
eta_req(M) = M(K_S+N0) / [K_S(K_i+M)]     the threshold, and it climbs with M
M+         = K_S·K_i/N0                   where eta_req crosses unity
```

### Parameter dictionary — the single source of truth

Replacing this block regenerates every output consistently. These five values are
the inputs of Table 1; everything else in the paper is arithmetic on them
(Supplementary Table A.1).

| Symbol | Quantity | Value | Status |
|---|---|---|---|
| `K_S` | SIRT1 Michaelis constant for NAD⁺ | 29 µmol L⁻¹ | measured, one study |
| `K_I` | SIRT1 inhibition constant for nicotinamide (IC₅₀ = *K*ᵢ) | 175 µmol L⁻¹ | measured, same study, read from its figure panels |
| `N_UN` | nuclear free NAD⁺, unstressed | 100 µmol L⁻¹ | biosensor measurement |
| `N_DP` | nuclear free NAD⁺, depleted | 25 µmol L⁻¹ | assumed, fourfold fall |
| `M0` | resting intracellular nicotinamide | 30 µmol L⁻¹ | measured in murine tissues, not in keratinocytes |
| `ETA` | highest published elasticity | 0.34 | measured |

Sensitivity of every derived quantity to the contested inputs is tabulated in
`data/table_B2_sensitivity.csv` and `data/table_B2_KS_alternative.csv` (summarised
in Supplementary Table B.2). At the resting concentration the conclusion is not invariant: three
of the nine parameter sets let η = 0.34 clear the threshold there. At the
concentrations at which nicotinamide is actually used it is invariant across every row.

## Files

| File | What it is |
|---|---|
| `verify_values.py` | prints every derived number quoted in the manuscript, beside the value printed in the paper |
| `figure_1.py` | Figure 1 — every located measurement, by tissue, with the NAPRT column and the branch-and-state strip |
| `figures_3_4.py` | Figures 3 and 4 from the model, as submitted (logarithmic nicotinamide axes, 1 µmol L⁻¹ to 30 mmol L⁻¹), and the separate panel files |
| `figure_prisma_flow.py` | the PRISMA-ScR flow of records of the scoping audit (`figures/Figure_PRISMA_flow.eps`) |
| `count_enzyme_mentions.py` | reproduces the enzyme-naming counts of Supplementary Table S3, panel C from PubMed and PubMed Central |
| `_fontreg.py` | registers Nimbus Sans with matplotlib where fontconfig does not expose it |
| `graphical_abstract.py` | the graphical abstract |
| `data/` | the extracted and computed tables, as CSV: `table_B1_*`, `table_B2_*` and `table_C1_*` hold the rows behind Supplementary Tables B.1, B.2 and C.1; `figure1_*`, `figure2_*`, `figure4a_*` and `figure4b_*` the values behind those figures; `sweep_M0_thresholds.csv`, `output_grid_by_NAD.csv` and `located_series_verdicts.csv` further sweeps and the series assessed in §6.1 |
| `audit/` | the scoping-audit record: PRISMA-ScR flow, coding manual, and the ten records that state the constraint |
| `figures/` | the two figures the article cites from this archive (below), and the output of the scripts once run |
| `requirements.txt` | tested dependency versions |
| `CITATION.cff`, `.zenodo.json` | citation and archive metadata |
| `VERIFICATION.md` | how to check each kind of claim in the paper, and where judgement was exercised |
| `DEPOSIT_MAP.md` | where each reference in the article to the deposited record is answered |
| `AUDIT_NOTES.md`, `TRIAL_EXTRACTION.md`, `MODEL_NOTES.md` | the audit, the trial extraction and the contested parameters, in prose |
| `AI_USE.md` | the record behind the article's AI declaration |
| `UPLOAD_CHECKLIST.md` | what to verify before publishing a release, and what to update afterwards |

**Figure 2 is a hand-drawn pathway schematic and has no generating script.** Its
source values are in `data/figure2_trial_nodes.csv`.

`figures/` holds two deposited figures that the article cites from this archive:
`Figure_PRISMA_flow.eps`, the PRISMA-ScR flow of records (regenerated by
`figure_prisma_flow.py`), and `Figure_trial_nodes_log.eps`, the node values of
the five trials of Figure 2 on one logarithmic scale (no generating script; its
values are in `data/figure2_trial_nodes.csv`). Everything else the scripts write
is placed there when they are run and is not committed.

## The literature audit

`audit/` holds the record behind Supplementary Table S3 and §1. PubMed was searched for reviews
published 2020–2026 carrying NAD in the title with any vitamin B3 precursor term
(236 records, full text obtained for 176); a second search of the same period
requiring a precursor term in the title instead added 121. Across 297 full-text
reviews, ten state that NAMPT is subject to product or feedback inhibition, and
none converts the statement into a threshold, a ceiling or a testable criterion.

The search string in `audit/` reproduces the 236 records exactly, and the PubMed
Central mapping returns the same 150 full texts, so the retrieval step can be
repeated from the string alone.

| File | What it is |
|---|---|
| `prisma_flow.csv` | records at each stage, matching `figures/Figure_PRISMA_flow.eps` |
| `coding_manual.csv` | the three axes and the rule applied to each |
| `records_stating_inhibition_search1.csv` | the five records of the primary search, with PMID and how the statement appears |
| `records_stating_inhibition_search2.csv` | the five of the second search |
| `prisma_scr_checklist.csv` | the completed PRISMA-ScR checklist, 22 items, with the location of each |
| `retrieval_record.csv` | all 236 records: PMID, PMC identifier, whether full text came from PMC, and the screen class |
| `enzyme_mention_counts.csv` | NAMPT and NAPRT mentions per record, body text and whole deposited text |
| `screen_adjudication.csv` | the 21 records the screen returned and the three found outside PMC: eligible or not, target named, and the reason for each exclusion |

## Reproducing

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python3 verify_values.py            # every derived number, against the paper
python3 figure_1.py         # Figure 1
python3 figures_3_4.py       # Figures 3 and 4, and the panels
python3 figure_prisma_flow.py # PRISMA-ScR flow of records
```

`verify_values.py` prints the manuscript's own value beside each computed one, so
a mismatch is visible without opening the paper. `VERIFICATION.md` sets out what
else can be checked and where judgement was exercised.

Figures are drawn at 190 mm (Elsevier full-page width) with 8 pt text, above the
7 pt minimum at final printed size, as vector EPS with a 600 dpi LZW TIFF
alongside. The scripts set `FONT = "Nimbus Sans"`, which is metric-compatible with Helvetica
and Arial. `_fontreg.py` registers it from the URW base-35 set that ships with
Ghostscript; substitute a locally available equivalent if neither is present.

## Notes on scope

The model implements sirtuin-dependent output only. PARP1, CD38 and the redox
couples are not represented, and equation 1 omits the substrate inhibition of
NAMPT by nicotinamide, so its output is an **upper bound**: the entrance penalty
can only worsen it. This is stated in the manuscript and repeated here so the
code is not read as a complete model of NAD⁺ metabolism.

Neither η nor η_req is a measurement. Both are arithmetic — one on published
percentages, the other on the constants above — and neither carries an
experimental error term.

## Licence

Code is released under the MIT Licence (`LICENSE`). The manuscript text and
figures are subject to the publisher's terms. The CSV files under `data/` and
`audit/` are the authors' own extraction and coding record and are released under
the same terms as the code.

## Contact

Tae-Hoo Yi — drhoo@khu.ac.kr
ORCID [0000-0001-9369-6542](https://orcid.org/0000-0001-9369-6542)
