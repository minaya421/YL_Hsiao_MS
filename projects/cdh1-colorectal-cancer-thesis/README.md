# CDH1 (E-Cadherin) Expression and Colorectal Cancer Progression

**Master's thesis research overview | Tunghai University | 2026**

This is a documentation-only presentation of the master's thesis **"Using RNA-Sequence Database to Analyze the Correlation Between CDH1 (E-Cadherin) Expression and the Progression of Colorectal Cancer."** It introduces the research background, aims, TCGA-COAD cohort, sample selection, statistical methods, findings, interpretation, limitations, figures, and references.

**No source code is included in this project.** The original Python scripts used during the research are maintained in a separate repository on the author's GitHub profile.

## Thesis information

| Item | Details |
|---|---|
| Author | Yu-Ling Hsiao |
| Institution | Department of Life Science, Tunghai University |
| Supervisor | Ren-Shiang Chen, Ph.D. |
| Date | July 2026 |
| Dataset | TCGA-COAD public bulk RNA-seq |
| Scope | CDH1 expression and associations with nine related genes across colorectal cancer stages |

## Abstract

This study investigated whether CDH1 (E-cadherin) mRNA expression decreases during colorectal cancer progression as predicted by the traditional epithelial-mesenchymal transition (EMT) model, and whether CDH1 expression is associated with genes involved in EMT, tumor-cell adhesion and migration, vesicle trafficking, and stemness. Public bulk RNA-seq data from TCGA-COAD were obtained through the Genomic Data Commons. After sample review and stage harmonization, the cohort comprised 439 primary tumor samples and 41 normal samples.

Ten genes were analyzed: **CDH1, CDH2, SNAI1, TWIST1, ZEB1, PIK3CA, PTK2, RAB5A, RAB11A, and POU5F1**. The statistical workflow included Mann–Whitney U tests, Kruskal–Wallis tests, Dunn's post-hoc comparisons, stage-specific Spearman rank correlations, principal component analysis (PCA), and Benjamini–Hochberg false discovery rate (FDR) correction.

CDH1 did not differ significantly between normal and tumor samples and did not show a significant expression shift across the analyzed tumor stages. PTK2 was the only gene with a significant overall stage-group difference after FDR correction (H = 15.0189, FDR = 0.0466); the post-hoc comparison identified a difference between Stage IIA and Stage IV (FDR = 0.0061). Stage-specific correlation patterns showed that CDH1's associations with PTK2, PIK3CA, RAB5A, and RAB11A varied across stages. PCA showed that PC1 and PC2 explained 37.6% and 22.5% of the variance, respectively.

The findings suggest that CDH1 mRNA abundance alone is insufficient as a single indicator of colorectal cancer stage or prognosis. The observed patterns motivate further investigation of focal-adhesion signaling and RAB-mediated vesicle trafficking in E-cadherin regulation. Correlation and PCA, however, do not establish molecular causation or direct interactions.

## Research questions

1. Does CDH1 mRNA expression decrease across colorectal cancer progression in accordance with the traditional EMT model?
2. Does CDH1 show stage-dependent expression associations with selected genes related to EMT, signaling, adhesion/migration, vesicle transport, and stemness?

## Cohort and methods at a glance

- **Dataset:** TCGA-COAD, public bulk RNA-seq; GDC Data Release 45.0.
- **Final cohort:** 439 tumor samples and 41 normal samples.
- **Expression measure:** TCGA TPM values; boxplots display log2(TPM + 1).
- **Genes:** 10 selected genes spanning EMT markers/TFs, PI3K/FAK-related signaling, RAB-family vesicle trafficking, and OCT4.
- **Statistics:** Mann–Whitney U, Kruskal–Wallis, Dunn post-hoc, Spearman correlation, PCA, and Benjamini–Hochberg FDR correction.

## Key findings

| Analysis | Finding |
|---|---|
| Normal vs tumor | CDH1, CDH2, PIK3CA, and RAB11A were not significant after FDR correction; six other genes showed significant differences. |
| Across tumor stages | PTK2 was the only gene with a significant Kruskal–Wallis result after FDR correction (FDR = 0.0466). |
| Post-hoc test | PTK2 differed between Stage IIA and Stage IV (FDR = 0.0061). |
| Correlation | CDH1's associations with selected genes changed by stage and did not follow a simple, consistently negative relationship with EMT transcription factors. |
| PCA | PC1 explained 37.6% and PC2 22.5% of the variance; samples did not form clear stage-specific clusters. |

## Project navigation

- [Research background and rationale](docs/01-background-and-rationale.md)
- [Research aims and gene panel](docs/02-aims-and-gene-panel.md)
- [Data source and sample selection](docs/03-data-and-sample-selection.md)
- [Statistical methods](docs/04-statistical-methods.md)
- [Results](docs/05-results.md)
- [Discussion](docs/06-discussion.md)
- [Limitations and interpretation boundaries](docs/07-limitations.md)
- [Glossary](docs/08-glossary.md)
- [Figures and tables index](docs/09-figures-and-tables.md)
- [References](docs/10-references.md)

## Selected figures

### Correlation structure in normal tissues

![Normal tissue Spearman heatmap](figures/fig02_normal_spearman_heatmap.png)

### Stage-specific correlation patterns

| Stage I | Stage IIA |
|---|---|
| ![Stage I](figures/fig06_stage_I_heatmap.png) | ![Stage IIA](figures/fig07_stage_IIA_heatmap.png) |

| Stage IIIB | Stage IIIC |
|---|---|
| ![Stage IIIB](figures/fig08_stage_IIIB_heatmap.png) | ![Stage IIIC](figures/fig09_stage_IIIC_heatmap.png) |

### Principal component analysis

![PCA biplot](figures/fig11_pca_biplot.png)

See the [figure index](docs/09-figures-and-tables.md) for all included images and their original thesis page references. The BioRender-based mechanism illustration (Thesis Figure 1) is not redistributed here pending confirmation of its reuse license.

## Scope and interpretation notes

- The analyzed cohort is TCGA-COAD; results should not automatically be generalized to every colorectal cancer subsite or population.
- All tumor samples were primary tumors. Stage IV samples therefore represent primary tumors from patients diagnosed with distant metastasis, not metastatic-lesion RNA-seq samples.
- mRNA abundance does not directly measure E-cadherin protein abundance, membrane localization, protein activity, or cell behavior.
- Correlation and PCA describe statistical co-variation; they do not prove direct molecular interactions, regulatory direction, or causation.
- Several stage groups had small sample sizes and were excluded from the main stage-based tests and correlations.

## Code availability

This documentation project intentionally contains **no Python source code, notebooks, tests, package configuration, or automated workflows**. The author's original research code is maintained separately in another repository linked from the [GitHub profile](https://github.com/minaya421).

## Source and citation

This project summarizes the author's 2026 master's thesis at the Department of Life Science, Tunghai University. For formal academic citation, cite the full thesis and consult the original publications listed in [References](docs/10-references.md).
