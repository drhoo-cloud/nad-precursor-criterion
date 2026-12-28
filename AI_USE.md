# Artificial intelligence use

Supporting record for the article's *Declaration of generative AI and AI-assisted technologies in the manuscript preparation process*, which reads:

> During the preparation of this work the authors used Claude (Anthropic) to improve language and readability and to write the plotting and calculation scripts in the deposited record. After using this tool, the authors reviewed and edited the content as needed and take full responsibility for the content of the publication.

**Tool.** Claude (Anthropic).

## 1. Language and readability

- Editing the text of the article for language and readability, including drafting the figure legends.
- Reorganising the article for submission to *Biomedicine & Pharmacotherapy*: moving the derivation, the enzyme-conditions table, the sensitivity sweep, the branch-assignment table and the audit counts into the Supplementary Material (Appendices A to C, Supplementary Table S3), moving the remaining supporting material into this archive, and correcting the reference numbering accordingly.

## 2. Plotting and calculation scripts

The scripts in this archive were written with the model's assistance:

- `verify_values.py` — the calculations of equations 1 and 2 and every derived quantity.
- `figure_1.py`, `figures_3_4.py`, `figure_prisma_flow.py`, `graphical_abstract.py` — the figures, including the two-panel layout of Figures 3 and 4.
- `count_enzyme_mentions.py` — the enzyme-naming counts of Supplementary Table S3, panel C.

The tables under `data/` that are computed rather than extracted (for example `data/figure4a_output_ratio.csv`) were produced by these scripts.

## 3. Checking

The model was also used to check numerical statements against the cited primary sources. Three corrections resulted, each checked against the source by the authors before it was made:

1. The ceramide concentration of §5.3 was corrected from micromolar to millimolar.
2. The direction of the fluorescence-lifetime change in §6.4 was reversed.
3. The tissue nicotinamide measurements now cited for M₀ were located.

## 4. What the authors did and are responsible for

The model, the equations, the choice of parameters and sources, and the interpretation are the authors'. The authors reviewed every script and every edit, verified every numerical output against `verify_values.py`, and take full responsibility for the content of the article and of this archive.

## 5. What the model was not used for

No generative AI tool was used to create or alter any image; the graphical abstract was built in code from geometric primitives, typeset text and a curve computed from the constants of Table 1, and no third-party image was used. No new experimental data are reported, and the model was not used to generate, impute or alter any data value.
