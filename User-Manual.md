<html>
<body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">📘 GenoMycAnalyzer (GMA)</h1><p><strong>GenoMycAnalyzer (GMA)</strong> is a comprehensive, automated bioinformatics pipeline designed for Whole Genome Sequencing (WGS) analysis of <em>Mycobacterium tuberculosis</em> (MTB).</p><h2>📋 Table of Contents</h2><ol><li><p><a href="https://www.google.com/search?q=%23overview" title="null">Overview</a></p></li><li><p><a href="https://www.google.com/search?q=%23installation" title="null">Installation</a></p></li><li><p><a href="https://www.google.com/search?q=%23database" title="null">Database Preparation</a></p></li><li><p><a href="https://www.google.com/search?q=%23usage" title="null">Usage and Arguments</a></p></li><li><p><a href="https://www.google.com/search?q=%23output" title="null">Output Structure</a></p></li><li><p><a href="https://www.google.com/search?q=%23slurm" title="null">HPC Slurm Execution</a></p></li><li><p><a href="https://www.google.com/search?q=%23methodology" title="null">Methodology and References</a></p></li><li><p><a href="https://www.google.com/search?q=%23citation" title="null">Citation</a></p></li></ol><h2>&lt;a id="overview"&gt;&lt;/a&gt;1. Overview</h2><p>GMA executes a complete workflow for MTB analysis:</p><ul><li><p><strong>Quality Control:</strong> Validates and trims raw reads using <strong>SeqKit</strong>, <strong>FastQC</strong>, and <strong>Cutadapt</strong>.</p></li><li><p><strong>Taxonomy:</strong> Identifies species using <strong>Kraken2</strong> and <strong>Bracken</strong>.</p></li><li><p><strong>Mapping:</strong> Aligns reads to H37Rv (NC_000962.3) using <strong>BWA-MEM</strong>.</p></li><li><p><strong>Variant Calling:</strong> Uses <strong>BCFtools</strong> and annotates with <strong>SnpEff</strong>.</p></li><li><p><strong>Spoligotyping:</strong> Uses <strong>SpoTyping</strong> logic.</p></li><li><p><strong>Lineage:</strong> Based on SNP barcodes (Napier et al. 2020).</p></li><li><p><strong>Drug Resistance:</strong> Custom logic based on <strong>WHO Catalogue 2nd ed</strong> + <strong>TB-Profiler</strong> integration.</p></li></ul><h2>&lt;a id="installation"&gt;&lt;/a&gt;2. Installation</h2><p>GMA is distributed as a <strong>Conda package</strong>.</p><h3>Quick Install</h3><pre><code># Create environment 'GMA' and install gmawgs
conda create -n GMA -c shyun -c bioconda -c conda-forge gma

# Activate environment
conda activate GMA

</code></pre><h3>Verification</h3><pre><code>gmawgs --help

</code></pre><h2>&lt;a id="database"&gt;&lt;/a&gt;3. Database Preparation</h2><p>The <strong>Kraken2 Database</strong> is <strong>NOT</strong> included due to size limits.</p><h3>Download Pre-built Database (Recommended)</h3><pre><code>mkdir -p /path/to/Kraken2_DB
wget [https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz](https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz)
tar -xvzf k2_standard_20240605.tar.gz -C /path/to/Kraken2_DB

</code></pre><h2>&lt;a id="usage"&gt;&lt;/a&gt;4. Usage and Arguments</h2><h3>Basic Command</h3><pre><code>gmawgs \
  -i /path/to/raw_fastq_dir \
  -o /path/to/output_dir \
  -d /path/to/Kraken2_DB \
  --run-tbprofiler \
  --pdf

</code></pre><h3>Key Options</h3>
Option | Description | Required
-- | -- | --
-i, --fastq | Input directory containing raw FastQ files (_R1/_R2 or _1/_2). | Yes
-o, --out | Output directory where results will be saved. | Yes
-d, --db | Path to the Kraken2 database directory. | Yes
-t, --threads | Number of CPU threads per sample. | No
--run-tbprofiler | Run TB-Profiler for validation. | Recommended
--pdf | Generate clinical PDF reports. | No

<h2>&lt;a id="output"&gt;&lt;/a&gt;5. Output Structure</h2><pre><code>Output_Directory/
├── 1_fastq_validate/      # Validation logs
├── 2_Filtered_Fastq/      # Trimmed FastQ
├── 3_fastqc/              # FastQC reports
├── 4_Aligned_Bams/        # BAM files
├── 5_QC/                  # Mapping stats
├── 6_Variant_Call/        # VCF &amp; SnpEff Annotation
├── 7_spoligotyping/       # SpoTyping results
├── 8_Kraken2/             # Species ID
├── 9_TBProfiler/          # TB-Profiler results
├── Reports_PDF/           # [Final] Clinical PDF Reports
└── GMA_{BatchID}.Integrated_Report.xlsx  # [Final] Integrated Summary

</code></pre><h2>&lt;a id="slurm"&gt;&lt;/a&gt;6. HPC Slurm Execution</h2><p>For analyzing large datasets on an HPC cluster, use <strong>Slurm Job Arrays</strong>.</p><h3>Example Submission Script</h3><pre><code>#!/bin/bash
#SBATCH -J GMA_Analysis
#SBATCH -N 1
#SBATCH -c 16
#SBATCH --mem=64G
#SBATCH -t 24:00:00

# 1. Load Conda Environment
source ~/miniconda3/etc/profile.d/conda.sh
conda activate GMA

# 2. Run GMA
gmawgs -i ./raw -o ./out -d ./db -s "Sample_Name" -t 16

</code></pre><h2>&lt;a id="methodology"&gt;&lt;/a&gt;7. Methodology and References</h2><h3>Drug Resistance</h3><ul><li><p><strong>WHO Catalogue (2nd ed):</strong> World Health Organization. (2021).</p></li><li><p><strong>TB-Profiler:</strong> Phelan, J.E., et al. (2019). <em>Genome Medicine</em>.</p></li></ul><h3>Lineage &amp; Typing</h3><ul><li><p><strong>Lineage (SNP barcodes):</strong> Napier, G., et al. (2020). <em>BMC Genomics</em>.</p></li><li><p><strong>Spoligotyping:</strong> Xia, E., et al. (2016). <em>Genome Medicine</em>.</p></li></ul><h3>Annotation</h3><ul><li><p><strong>SnpEff:</strong> Cingolani, P., et al. (2012). <em>Fly</em>.</p></li></ul><h2>&lt;a id="citation"&gt;&lt;/a&gt;8. Citation</h2><p>If you use GMA in your research, please cite:</p><blockquote><p><strong>Kim et al. (2024).</strong> "GenoMycAnalyzer: a web-based tool for species and drug resistance prediction for Mycobacterium genomes". <em>BMC Genomics</em>. <a href="https://link.springer.com/article/10.1186/s12864-024-10320-3" title="null">Link</a></p></blockquote><ul><li><p><strong>GitHub:</strong> <a href="https://github.com/IRCGP-Lab/gmawgs" title="null">https://github.com/IRCGP-Lab/gmawgs</a></p></li></ul><!--EndFragment-->
</body>
</html>📘 GenoMycAnalyzer (GMA)

GenoMycAnalyzer (GMA) is a comprehensive, automated bioinformatics pipeline designed for Whole Genome Sequencing (WGS) analysis of Mycobacterium tuberculosis (MTB).

📋 Table of Contents

[Overview](https://www.google.com/search?q=%23overview)

[Installation](https://www.google.com/search?q=%23installation)

[Database Preparation](https://www.google.com/search?q=%23database)

[Usage and Arguments](https://www.google.com/search?q=%23usage)

[Output Structure](https://www.google.com/search?q=%23output)

[HPC Slurm Execution](https://www.google.com/search?q=%23slurm)

[Methodology and References](https://www.google.com/search?q=%23methodology)

[Citation](https://www.google.com/search?q=%23citation)

<a id="overview"></a>1. Overview

GMA executes a complete workflow for MTB analysis:

Quality Control: Validates and trims raw reads using SeqKit, FastQC, and Cutadapt.

Taxonomy: Identifies species using Kraken2 and Bracken.

Mapping: Aligns reads to H37Rv (NC_000962.3) using BWA-MEM.

Variant Calling: Uses BCFtools and annotates with SnpEff.

Spoligotyping: Uses SpoTyping logic.

Lineage: Based on SNP barcodes (Napier et al. 2020).

Drug Resistance: Custom logic based on WHO Catalogue 2nd ed + TB-Profiler integration.

<a id="installation"></a>2. Installation

GMA is distributed as a Conda package.

Quick Install

# Create environment 'GMA' and install gmawgs
conda create -n GMA -c shyun -c bioconda -c conda-forge gma

# Activate environment
conda activate GMA



Verification

gmawgs --help



<a id="database"></a>3. Database Preparation

The Kraken2 Database is NOT included due to size limits.

Download Pre-built Database (Recommended)

mkdir -p /path/to/Kraken2_DB
wget [https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz](https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz)
tar -xvzf k2_standard_20240605.tar.gz -C /path/to/Kraken2_DB



<a id="usage"></a>4. Usage and Arguments

Basic Command

gmawgs \
  -i /path/to/raw_fastq_dir \
  -o /path/to/output_dir \
  -d /path/to/Kraken2_DB \
  --run-tbprofiler \
  --pdf



Key Options

Option

Description

Required

-i, --fastq

Input directory containing raw FastQ files (_R1/_R2 or _1/_2).

Yes

-o, --out

Output directory where results will be saved.

Yes

-d, --db

Path to the Kraken2 database directory.

Yes

-t, --threads

Number of CPU threads per sample.

No

--run-tbprofiler

Run TB-Profiler for validation.

Recommended

--pdf

Generate clinical PDF reports.

No

<a id="output"></a>5. Output Structure

Output_Directory/
├── 1_fastq_validate/      # Validation logs
├── 2_Filtered_Fastq/      # Trimmed FastQ
├── 3_fastqc/              # FastQC reports
├── 4_Aligned_Bams/        # BAM files
├── 5_QC/                  # Mapping stats
├── 6_Variant_Call/        # VCF & SnpEff Annotation
├── 7_spoligotyping/       # SpoTyping results
├── 8_Kraken2/             # Species ID
├── 9_TBProfiler/          # TB-Profiler results
├── Reports_PDF/           # [Final] Clinical PDF Reports
└── GMA_{BatchID}.Integrated_Report.xlsx  # [Final] Integrated Summary



<a id="slurm"></a>6. HPC Slurm Execution

For analyzing large datasets on an HPC cluster, use Slurm Job Arrays.

Example Submission Script

#!/bin/bash
#SBATCH -J GMA_Analysis
#SBATCH -N 1
#SBATCH -c 16
#SBATCH --mem=64G
#SBATCH -t 24:00:00

# 1. Load Conda Environment
source ~/miniconda3/etc/profile.d/conda.sh
conda activate GMA

# 2. Run GMA
gmawgs -i ./raw -o ./out -d ./db -s "Sample_Name" -t 16



<a id="methodology"></a>7. Methodology and References

Drug Resistance

WHO Catalogue (2nd ed): World Health Organization. (2021).

TB-Profiler: Phelan, J.E., et al. (2019). Genome Medicine.

Lineage & Typing

Lineage (SNP barcodes): Napier, G., et al. (2020). BMC Genomics.

Spoligotyping: Xia, E., et al. (2016). Genome Medicine.

Annotation

SnpEff: Cingolani, P., et al. (2012). Fly.

<a id="citation"></a>8. Citation

If you use GMA in your research, please cite:

Kim et al. (2024). "GenoMycAnalyzer: a web-based tool for species and drug resistance prediction for Mycobacterium genomes". BMC Genomics. [Link](https://link.springer.com/article/10.1186/s12864-024-10320-3)

GitHub: https://github.com/IRCGP-Lab/gmawgs