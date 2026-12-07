# Welcome to GenoMycAnalyzer (GMA) Wiki
> **Note (December 2026):** This repository holds GenoMycAnalyzer (GMA) v1 for whole-genome sequencing (conda package `gma` 1.1.x). It is kept for reproducibility and is no longer developed.
> GMA v2, which analyses WGS, hybrid-capture and amplicon data in one package, is at https://github.com/IRCGP-Lab/gma.

**GenoMycAnalyzer (GMA) CLI** is a comprehensive, automated bioinformatics pipeline designed for Whole Genome Sequencing (WGS) analysis of *Mycobacterium tuberculosis* (MTB).

It streamlines the entire process from raw data quality control to detailed clinical reporting, integrating multiple state-of-the-art tools and custom algorithms.

## 🚀 Quick Start

To install GMA immediately via Conda:

To install GMA v1 via Conda (the version must be given):

```bash
# 1. Create environment & install package
conda create -n GMA -c shyun -c bioconda -c conda-forge gma=1.1.7

# 2. Activate environment
conda activate GMA

# 3. Check help message
gmawgs --help
```

Give the version (`gma=1.1.7`). Without it, conda installs GMA v2 (`gma` 2.x), which is a different program.
TB-GPDB v1 results were produced with GMA 1.1.6 (`gma=1.1.6`).

## 📚 Documentation

For detailed instructions, including database setup, full usage options, and output interpretation, please visit the **[User Manual](User-Manual)**.

* 👉 **[User Manual](User-Manual)** : **Go here for the Full Documentation.**

---

**✉️ Citation**

If you use GMA in your research, please cite:

> **Kim et al. (2024).** "GenoMycAnalyzer: a web-based tool for species and drug resistance prediction for Mycobacterium genomes". *BMC Genomics*. [Link](https://link.springer.com/article/10.1186/s12864-024-10320-3)

**Contact:** Seung-Hyun Jung (hyun@catholic.ac.kr)
