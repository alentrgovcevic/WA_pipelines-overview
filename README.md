# Wheat Alliance — Bioinformatics Pipelines 🌾🧬

**Reproducible, HPC-orchestrated sequencing pipelines for plant–microbe research.** Amplicon/16S, RNA-seq, and shotgun metagenomics on GenomeDK (Aarhus University's SLURM cluster).

![compute](https://img.shields.io/badge/compute-GenomeDK%20HPC%20%C2%B7%20SLURM-red)
![workflow](https://img.shields.io/badge/orchestration-gwf-blue)
![repro](https://img.shields.io/badge/reproducible-conda%20%C2%B7%20pinned%20envs-success)

> Flagship pipeline: **WADKS1_Rhizotest** — shotgun metagenomics of the wheat **rhizoplane** (root-surface) microbiome, 23 paired-end Illumina samples across wheat genotypes and ploidy levels.

## The science
How do **wheat genotype and ploidy** (tetraploid AB vs. hexaploid ABD) shape the microbial community on the root surface? Secondary questions probe synthetic hexaploids, the domestication gradient (wild emmer → durum → modern cultivar), and N/P nutrient amendments.

## Pipeline
```mermaid
flowchart LR
  RAW["Raw paired-end reads"] --> QC["FastQC + trimming + read-parity QC"]
  QC --> HOST["Dual host-genome read removal"]
  HOST --> TAX["Kraken2 + Bracken (genus-level)"]
  HOST --> FUNC["HUMAnN3 (gene families + pathways)"]
  TAX --> DA["DESeq2 + ANCOM-BC2 differential abundance"]
  FUNC --> NPGENES["Targeted N-cycling / P-solubilization genes"]
  DA --> OUT["Results + figures"]
  NPGENES --> OUT
```

## Engineering & analytical highlights
- **gwf workflow orchestration** over SLURM — dependent steps, restartable, version-pinned `module load` + conda envs for reproducibility.
- **Dual host-reference read removal** — AB-genome samples mapped to *T. turgidum* Svevo v1, ABD to IWGSC RefSeq v2.1. Using one hexaploid reference for tetraploids would leave D-subgenome reads unmapped and *inflate* apparent microbial yield — a real confound this design removes.
- **Two complementary differential-abundance methods** (DESeq2 + ANCOM-BC2); concordant hits are treated as higher-confidence.
- **Function beyond 16S** — HUMAnN3 maps N-cycling (`nifH`, `nirK/S`, `nosZ`, `amoA`) and P-solubilization (`phoD`, `pqqC`, `gcd`) genes directly to the nutrient treatments.
- **Honest statistics** — power limits stated up front; only the AB-vs-ABD contrast (n≈9 vs n≈14) is inferential, the rest explicitly hypothesis-generating. Per-sample QC flags (`check_read_parity.py`) catch R1/R2 divergence.

## Tech stack
`gwf` · SLURM · conda/mamba · Python · R (DESeq2, ANCOM-BC2) · Kraken2 · Bracken · HUMAnN3 · FastQC

## Figures
_Add ordination plots / DAGs to `docs/`._

---
© 2026 Alen Trgovcevic. Research code is private; this repository is a public methods & architecture overview.
