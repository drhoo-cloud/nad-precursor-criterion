# Where to find each item the article calls "the deposited record"

The article refers to this archive eleven times, and its Supplementary Material three times more. This file maps each reference to the item that answers it, so a reader or reviewer does not have to search.

## References in the article

| Article location | What it asks for | File in this archive |
|---|---|---|
| §1, audit result | search string, coding manual, per-record codes, limitations of the audit | `audit/coding_manual.csv`, `audit/retrieval_record.csv`, `audit/records_stating_inhibition_search1.csv`, `audit/records_stating_inhibition_search2.csv`, `audit/screen_adjudication.csv`, `AUDIT_NOTES.md` |
| §4.1, the 1.31-fold value | why the true figure may be smaller still | `AUDIT_NOTES.md`, section 11 "The one amide-branch marker that clears the line" |
| §5.1, the competing K_S | the two circulating values and the measurement conditions of each | `MODEL_NOTES.md` §1; swept in `data/table_B2_KS_alternative.csv` |
| §6.2, the methylation account | NRF2 and N-methylnicotinamide | `MODEL_NOTES.md` §3 |
| Table 1, notes | the competing value of K_S and the sweep of resting nicotinamide | `MODEL_NOTES.md` §§1–2, `data/table_B2_KS_alternative.csv`, `data/sweep_M0_thresholds.csv` |
| Figure 1 legend (two references) | the three trials with no fold-change; doses, durations, baseline state and reported outcome for every plotted row | `data/figure2_trial_nodes.csv`, `data/figure1_human_rows.csv`, `data/figure1_plotted_values.csv`, `TRIAL_EXTRACTION.md` §6 |
| Figure 2 legend | the five trials; treated and placebo values, fold-changes and P values | `data/figure2_trial_nodes.csv`, `TRIAL_EXTRACTION.md`; the same values on one logarithmic scale, `figures/Figure_trial_nodes_log.eps` |
| Figure 4 legend | the plotted values and their derivations | `data/figure4a_output_ratio.csv`, `data/figure4b_eta_req_by_M.csv`, `data/sweep_M0_thresholds.csv`, `data/output_grid_by_NAD.csv`; drawn by `figures_3_4.py` |
| Data availability | analysis code, audit coding record, trial extraction, completed PRISMA-ScR checklist | `verify_values.py` and the figure scripts; `audit/`; `TRIAL_EXTRACTION.md`; `audit/prisma_scr_checklist.csv`, `audit/prisma_flow.csv`, `figures/Figure_PRISMA_flow.eps` |
| AI declaration | the plotting and calculation scripts written with the tool, and the record of its use | the scripts listed in `AI_USE.md` §2; `AI_USE.md` |

## References in the Supplementary Material

| Location | What it asks for | File in this archive |
|---|---|---|
| Front page | analysis code, per-record codes and coding manual | `verify_values.py`, the figure scripts, `audit/coding_manual.csv`, `audit/retrieval_record.csv` |
| Supplementary Table S3, notes (two references) | the second search; per-record codes, coding manual and audit limitations; the 5.8 : 1 naming ratio of panel C | `AUDIT_NOTES.md` §§7–9, `audit/records_stating_inhibition_search2.csv`, `audit/enzyme_mention_counts.csv` (produced by `count_enzyme_mentions.py`), `audit/coding_manual.csv` |

Further supporting files not tied to a single sentence: `data/located_series_verdicts.csv` (the published series assessed against the criterion, §6.1), `data/table_B1_enzyme_parameters.csv`, `data/table_C1_compound_branch.csv` and `data/table_C1_route_by_compound.csv` (the source rows behind Supplementary Tables B.1 and C.1), and `data/table_B2_sensitivity.csv` (the full sweep behind Supplementary Table B.2).

## What is **not** here, because it is in the article or its Supplementary Material

| Item | Where it is |
|---|---|
| Inputs to equations 1 and 2 | **Table 1** |
| Derivation of equations 1 and 2 and of M\*; the derived quantities; the IC₅₀ = K_i substitution; what the model omits | **Supplementary Appendix A** (with Table A.1) |
| Enzyme identity and assay conditions to the STRENDA standard | **Supplementary Table B.1** |
| Sensitivity of every derived quantity to the three contested inputs | **Supplementary Table B.2** |
| Branch by compound and by route | **Supplementary Table C.1** |
| Audit counts | **Supplementary Table S3** |
| PRISMA-ScR flow and checklist; the five-trial extraction | **Supplementary Fig. S1, Tables S1 and S2** |
| The four decisive measurements | **§6.4** |
