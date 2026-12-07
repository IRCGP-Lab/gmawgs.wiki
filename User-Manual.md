# 📘 GenoMycAnalyzer (GMA) CLI User Manual

GenoMycAnalyzer (GMA) CLI is a comprehensive, automated bioinformatics pipeline designed for Whole Genome Sequencing (WGS) analysis of *Mycobacterium tuberculosis* (MTB). It streamlines the process from raw data quality control to detailed clinical reporting, integrating multiple state-of-the-art tools and custom algorithms.

## 📋 Table of Contents

1. [Overview](#1-overview)
2. [Installation](#2-installation)
3. [Database Preparation](#3-database-preparation)
4. [Usage and Arguments](#4-usage-and-arguments)
5. [Output Structure and Interpretation](#5-output-structure-and-interpretation)
6. [HPC Slurm Execution](#6-hpc-slurm-execution)
7. [Methodology and References](#7-methodology-and-references)

## 1. Overview

GMA CLI executes a complete workflow for MTB analysis:

* **Quality Control:** Validates and trims raw reads using SeqKit, FastQC, and Cutadapt.
* **Taxonomy & Contamination Check:** Identifies species and detects potential contamination using Kraken2 and Bracken.
* **Mapping:** Aligns reads to the H37Rv reference genome (NC_000962.3) using BWA-MEM.
* **Variant Calling & Annotation:** Identifies SNPs and Indels using BCFtools.
  * Annotates variants using SnpEff to predict functional effects.
* **Spoligotyping:** Predicts spoligotypes using SpoTyping.
* **Lineage Identification:** Determines lineages based on specific SNP barcodes described in *Napier et al. (2020, PMID: 33317631)*.
* **Drug Resistance Prediction:**
  * Utilizes custom logic based on the *WHO Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance, 2nd ed*.
  * Integrates TB-Profiler results for cross-validation and comprehensive profiling.
* **Reporting:** Generates PDF reports and an Integrated Excel Summary.

## 2. Installation

gmawgs CLI is distributed as a Conda package.<br>
<br>
**Quick Install**<br>
You can install gmawgs and create an environment in a single command.

```bash
# Create environment 'GMA' and install package
conda create -n GMA -c shyun -c bioconda -c conda-forge gma=1.1.7

# Activate environment
conda activate GMA
```
Give the version (`gma=1.1.7`). Without it, conda installs GMA v2 (`gma` 2.x), which is a different program.
<br>

**Verification**
<br>
Check if the tool is installed correctly:

```bash
gmawgs --help
```
*Note: SnpEff and TB-Profiler databases will be configured automatically during the post-installation process.*

## 3. Database Preparation
Due to file size limitations, the **Kraken2/Bracken Database** is **NOT** included in the Conda package. You must prepare this database before running the pipeline.<br>

**Download Pre-built Database (Recommended)**<br>
We recommend using the "Standard" database from the [Ben Langmead Lab](https://benlangmead.github.io/aws-indexes/k2).

```bash
# 1. Create a directory for the database
mkdir -p /path/to/Kraken2_DB

# 2. Download the Standard database (e.g., Standard-16 or Standard)
wget [https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20251015.tar.gz](https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20251015.tar.gz)

# 3. Extract the archive
tar -xvzf k2_standard_20251015.tar.gz -C /path/to/Kraken2_DB
```

## 4. Usage and Arguments
GMA supports Batch Mode (processing all files in a directory sequentially) and Single Sample Mode (ideal for HPC Job Arrays).<br>
<br>
**Basic Command (Batch Mode)**<br>
Process all paired-end FastQ files (_R1/_R2 or _1/_2) in a directory.

```bash
gmawgs \
  -i /path/to/raw_fastq_dir \
  -o /path/to/output_dir \
  -d /path/to/Kraken2_DB \
```
<br>

**Full Options Example**

```bash
gmawgs \
  -i ./raw_data \
  -o ./results \
  -d ./Kraken2_DB \
  -t 32 \
  --run-tbprofiler \
  --merge-reports \
  --pdf \
  --all-columns \
  --min-vaf 10 \
  --max-who-group 2 \
  --nextseq
```
<br>

**Detailed Arguments**

| Option | Description | Required |
| :--- | :--- | :---: |
| `-i`, `--fastq` | Input directory containing raw FASTQ files. | **Yes** |
| `-o`, `--out` | Output directory where results will be saved. | **Yes** |
| `-d`, `--db` | Path to the Kraken2 database directory. | **Yes** |
| `-t`, `--threads` | Number of CPU threads per sample (Default: 16). | No |
| `--run-tbprofiler` | Run TB-Profiler for validation. | Recommended |
| `--pdf` | Generate individual PDF reports. | No |
| `--merge-reports` | Merge TB-Profiler results into the final gmawgs summary table. | No |

### 5. Output Structure and Interpretation
gmawgs generates a comprehensive directory structure containing intermediate and final results.

```
Output_Directory/
├── 1_fastq_validate/                 # Validation logs
├── 2_Filtered_Fastq/                 # Quality trimmed FASTQ files
├── 3_fastqc/                         # FastQC reports (Pre/Post trimming)
├── 4_Aligned_Bams/                   # BAM files
├── 5_QC/                             # Mapping statistics (Depth, Coverage, MAPQ)
├── 6_Variant_Call/                   # VCF files & SnpEff Annotations
├── 7_spoligotyping/                  # Spoligotype and lineage output files
├── 8_Kraken2/                        # Taxonomy classification
├── 9_TBProfiler/                     # TB-Profiler output
├── Reports_PDF/                      # PDF Reports
├── processing_failures.log           # Log of failed samples
├── {BatchID}.variants.tsv            # GMA variant File
├── {BatchID}.gDST_summary.tsv        # GMA Summary File
└── {BatchID}.Integrated_Report.xlsx  # Master Summary File (GMA + TB-Profiler)
```
<br>

**Key Result Files**

**1. Integrated Report (`.xlsx`)**<br>
A single Excel file summarizing the entire batch (GMA + TB-Profiler).

* **General Info:** Sample ID, Species, Reads count, Mapping Depth...
* **Genotyping:** Main Lineage, Sub-lineage, Spoligotype.
* **Drug Resistance (gDST):** Phenotype prediction (R/S).
* **Mutations:** Detailed list of resistance-conferring mutations detected.
* **TB-Profiler:** Detailed list of TB-Profiler.<br>

**2. Variant Files (`6_Variant_Call/`)**<br>
* **`{Sample}_filtered.vcf`**: The standard VCF file containing high-quality variants filtered by depth and quality scores.
* **`{Sample}.ann.tsv`**: A tab-separated file derived from SnpEff. It contains detailed annotation (Gene, HGVS.p, Effect, WHO Group).<br>

**3. PDF Report (`Reports_PDF/`)**<br>
A printable report designed for clinical use, highlighting Species, Lineage, and Drug Susceptibility Profile.


## 6. HPC Slurm Execution
For analyzing large datasets on an HPC cluster, use Slurm Job Arrays.<br>
<br>
**Example Submission Script**

```bash
#!/bin/bash
#SBATCH -J GMA_Analysis
#SBATCH -p partition_name
#SBATCH -N 1
#SBATCH -c 16
#SBATCH --mem=64G
#SBATCH -t 24:00:00
#SBATCH -o logs/%x_%A_%a.log

# 1. Load Conda Environment (Modify path to your conda)
source ~/miniconda3/etc/profile.d/conda.sh
conda activate GMA

# 2. Define Paths
RAW_DIR="/path/to/raw_data"
OUT_DIR="/path/to/result"
DB_DIR="/path/to/kraken2_db"

# 3. Create Sample List & Submit Array Job
if [ -z "$SLURM_ARRAY_TASK_ID" ]; then
    find "$RAW_DIR" -maxdepth 1 \( -name "*_R1*.gz" -o -name "*_1.gz" \) > sample_list.txt
    FILE_CNT=$(wc -l < sample_list.txt)
    sbatch --array=1-${FILE_CNT}%20 $0
    exit 0
fi

# 4. Run GMA for Single Sample
SAMPLE_FILE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" sample_list.txt)
BASENAME=$(basename "$SAMPLE_FILE")
SAMPLE_NAME=$(echo "$BASENAME" | sed -E 's/_R1.*//' | sed -E 's/_1\..*//')

gmawgs \
    -i "$RAW_DIR" \
    -o "$OUT_DIR" \
    -d "$DB_DIR" \
    -s "$SAMPLE_NAME" \
    -t 16 \
    --run-tbprofiler \
    --pdf
```

## 7. Methodology and References

GenoMycAnalyzer integrates specific logic and databases for high-precision analysis.

* **Drug Resistance:** Custom logic based on WHO Catalogue 2nd ed (2021) and TB-Profiler (Phelan et al., 2019).
* **Lineage:** SNP barcodes from Napier et al. (2020)
* **Spoligotyping:** SpoTyping (Xia et al., 2016).
* **Annotation:** SnpEff (Cingolani et al., 2012).

### ✉️ Citation

If you use GMA in your research, please cite:

> **Kim et al. (2024).** "GenoMycAnalyzer: a web-based tool for species and drug resistance prediction for Mycobacterium genomes". *BMC Genomics*. [Link](https://link.springer.com/article/10.1186/s12864-024-10320-3)

* **GitHub:** [https://github.com/IRCGP-Lab/gmawgs](https://github.com/IRCGP-Lab/gmawgs)