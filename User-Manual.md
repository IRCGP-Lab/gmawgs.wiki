<html>
<body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">📘 GenoMycAnalyzer (GMA)</h1><p><strong>GenoMycAnalyzer (GMA)</strong> is a comprehensive, automated bioinformatics pipeline designed for Whole Genome Sequencing (WGS) analysis of <em>Mycobacterium tuberculosis</em> (MTB). It streamlines the process from raw data quality control to detailed clinical reporting, integrating multiple state-of-the-art tools and custom algorithms.</p><h2>📋 Table of Contents</h2><ol><li><p><a href="https://www.google.com/search?q=%231-overview" title="null">Overview</a></p></li><li><p><a href="https://www.google.com/search?q=%232-installation" title="null">Installation</a></p></li><li><p><a href="https://www.google.com/search?q=%233-database-preparation" title="null">Database Preparation</a></p></li><li><p><a href="https://www.google.com/search?q=%234-usage--arguments" title="null">Usage &amp; Arguments</a></p></li><li><p><a href="https://www.google.com/search?q=%235-output-structure--interpretation" title="null">Output Structure &amp; Interpretation</a></p></li><li><p><a href="https://www.google.com/search?q=%236-hpc--slurm-execution" title="null">HPC / Slurm Execution</a></p></li><li><p><a href="https://www.google.com/search?q=%237-methodology--references" title="null">Methodology &amp; References</a></p></li><li><p><a href="https://www.google.com/search?q=%23citation" title="null">Citation</a></p></li></ol><h2>1. Overview</h2><p>GMA executes a complete workflow for MTB analysis:</p><ul><li><p><strong>Quality Control:</strong> Validates and trims raw reads using <strong>SeqKit</strong>, <strong>FastQC</strong>, and <strong>Cutadapt</strong>.</p></li><li><p><strong>Taxonomy &amp; Contamination Check:</strong> Identifies species and detects potential contamination using <strong>Kraken2</strong> and <strong>Bracken</strong>.</p></li><li><p><strong>Mapping:</strong> Aligns reads to the H37Rv reference genome (NC_000962.3) using <strong>BWA-MEM</strong>.</p></li><li><p><strong>Variant Calling &amp; Annotation:</strong> * Identifies SNPs and Indels using <strong>BCFtools</strong>.</p><ul><li><p>Annotates variants using <strong>SnpEff</strong> (v5.2) to predict functional effects (e.g., missense, frameshift).</p></li></ul></li><li><p><strong>Spoligotyping:</strong> Predicts spoligotypes using <strong>SpoTyping</strong>.</p></li><li><p><strong>Lineage Identification:</strong> Determines lineages based on specific <strong>SNP barcodes</strong> described in <em>Napier et al. (2020, PMID: 33317631)</em>.</p></li><li><p><strong>Drug Resistance Prediction:</strong></p><ul><li><p>Utilizes custom logic based on the <strong>WHO Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance, 2nd ed</strong>.</p></li><li><p>Integrates <strong>TB-Profiler</strong> results for cross-validation and comprehensive profiling.</p></li></ul></li><li><p><strong>Reporting:</strong> Generates clinical-grade <strong>PDF reports</strong> and an <strong>Integrated Excel Summary</strong>.</p></li></ul><h2>2. Installation</h2><p>GMA is distributed as a <strong>Conda package</strong>. We recommend creating a new environment with all required channels specified.</p><h3>Quick Install</h3><p>Run the following command to create an environment named <code>GMA</code> and install the package:</p><pre><code># Create environment 'GMA' and install gmawgs
conda create -n GMA -c shyun -c bioconda -c conda-forge gma

# Activate environment
conda activate GMA
</code></pre><h3>Verification</h3><p>Check if the tool is installed correctly:</p><pre><code>gmawgs --help
</code></pre><p><em>Note: SnpEff and TB-Profiler databases will be configured automatically during the post-installation process.</em></p><h2>3. Database Preparation</h2><p>Due to file size limitations, the <strong>Kraken2/Bracken Database</strong> is <strong>NOT</strong> included in the Conda package. You must prepare this database before running the pipeline.</p><h3>Option A: Download Pre-built Database (Recommended)</h3><p>We recommend using the "Standard" database from the <a href="https://benlangmead.github.io/aws-indexes/k2" title="null">Ben Langmead Lab</a>.</p><pre><code># 1. Create a directory for the database
mkdir -p /path/to/Kraken2_DB

# 2. Download the Standard database (e.g., Standard-16 or Standard)
wget [https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz](https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz)

# 3. Extract the archive
tar -xvzf k2_standard_20240605.tar.gz -C /path/to/Kraken2_DB
</code></pre><h2>4. Usage &amp; Arguments</h2><p>GMA supports <strong>Batch Mode</strong> (processing all files in a directory sequentially) and <strong>Single Sample Mode</strong> (ideal for HPC Job Arrays).</p><h3>Basic Command (Batch Mode)</h3><p>Process all paired-end FastQ files (<code>_R1/_R2</code> or <code>_1/_2</code>) in a directory.</p><pre><code>gmawgs \
  -i /path/to/raw_fastq_dir \
  -o /path/to/output_dir \
  -d /path/to/Kraken2_DB \
  --run-tbprofiler \
  --pdf
</code></pre><h3>Full Options Example</h3><p>An example using all available features, including filtering and reporting options.</p><pre><code>gmawgs \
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
</code></pre><h3>Detailed Arguments</h3><h4>Essential Options</h4>
Option | Description | Required
-- | -- | --
-i, --fastq | Input directory containing raw FastQ files (_R1/_R2 or _1/_2). | Yes
-o, --out | Output directory where results will be saved. | Yes
-d, --db | Path to the Kraken2 database directory. | Yes

<h2>5. Output Structure &amp; Interpretation</h2><p>GMA generates a comprehensive directory structure containing intermediate and final results.</p><pre><code>Output_Directory/
├── 1_fastq_validate/          # SeqKit validation logs
├── 2_Filtered_Fastq/          # Quality trimmed FastQ files (Cutadapt)
├── 3_fastqc/                  # FastQC reports (Pre/Post trimming)
├── 4_Aligned_Bams/            # BAM files (Sorted, MarkDup, Indexed)
├── 5_QC/                      # Mapping statistics (Depth, Coverage, MAPQ)
├── 6_Variant_Call/            # VCF files &amp; SnpEff Annotations
│   ├── {Sample}.vcf           # Raw VCF
│   ├── {Sample}_filtered.vcf  # Quality filtered VCF
│   └── {Sample}.ann.tsv       # SnpEff annotated tabular variants
├── 7_spoligotyping/           # SpoTyping output files
├── 8_Kraken2/                 # Taxonomy classification (Report &amp; Bracken)
├── 9_TBProfiler/              # TB-Profiler output (JSON, Text, VCF)
├── Reports_PDF/               # [Final] Clinical PDF Reports
├── processing_failures.log    # Log of failed samples
└── GMA_{BatchID}.Integrated_Report.xlsx  # [Final] Master Summary File
</code></pre><h3>Key Result Files Description</h3><h4>1. Integrated Report (<code>.xlsx</code>)</h4><p>A single Excel file summarizing the entire batch.</p><ul><li><p><strong>General Info:</strong> Sample ID, Species, Reads count, Mapping Depth.</p></li><li><p><strong>Genotyping:</strong> Main Lineage, Sub-lineage (SNP-based), Spoligotype.</p></li><li><p><strong>Drug Resistance (gDST):</strong> Phenotype prediction (R/S) for 1st/2nd line drugs.</p></li><li><p><strong>Mutations:</strong> Detailed list of resistance-conferring mutations detected.</p></li></ul><h4>2. Variant Files (<code>6_Variant_Call/</code>)</h4><ul><li><p><strong><code>{Sample}_filtered.vcf</code></strong>: The standard VCF file containing high-quality variants filtered by depth and quality scores. Use this for phylogenetic analysis.</p></li><li><p><strong><code>{Sample}.ann.tsv</code></strong>: A tab-separated file derived from SnpEff. It contains detailed annotation for each variant, including:</p><ul><li><p><strong>Gene:</strong> The affected gene name (e.g., <em>katG</em>, <em>rpoB</em>).</p></li><li><p><strong>HGVS.p / HGVS.c:</strong> Protein and DNA level changes.</p></li><li><p><strong>Effect:</strong> Variant effect (e.g., <em>missense_variant</em>).</p></li><li><p><strong>WHO Group:</strong> Confidence level of association with drug resistance (Group 1-5).</p></li></ul></li></ul><h4>3. Clinical PDF Report (<code>Reports_PDF/</code>)</h4><p>A printable report designed for clinical use, highlighting:</p><ul><li><p>Species &amp; Lineage information.</p></li><li><p>Drug Susceptibility Profile (Resistant/Susceptible).</p></li><li><p>Detected mutations with VAF (Variant Allele Frequency) and WHO grading.</p></li><li><p>Large deletions in resistance-associated genes.</p></li></ul><h2>6. HPC / Slurm Execution</h2><p>For analyzing large datasets on an HPC cluster, use <strong>Slurm Job Arrays</strong> to distribute the workload.</p><h3>Example Submission Script (<code>submit_gma.sh</code>)</h3><pre><code>#!/bin/bash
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

# 3. Create Sample List &amp; Submit Array Job
if [ -z "$SLURM_ARRAY_TASK_ID" ]; then
    # Find valid input files
    find "$RAW_DIR" -maxdepth 1 \( -name "*_R1*.gz" -o -name "*_1.fastq.gz" -o -name "*_1.fq.gz" \) &gt; sample_list.txt
    FILE_CNT=$(wc -l &lt; sample_list.txt)
    
    # Submit array job (e.g., 20 concurrent jobs)
    sbatch --array=1-${FILE_CNT}%20 $0
    exit 0
fi

# 4. Run GMA for Single Sample
SAMPLE_FILE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" sample_list.txt)
BASENAME=$(basename "$SAMPLE_FILE")
# Robust Sample Name Extraction
SAMPLE_NAME=$(echo "$BASENAME" | sed -E 's/_R1(_[0-9]+)?\.(fastq|fq)\.gz$//' | sed -E 's/_1\.(fastq|fq)\.gz$//')

gmawgs \
    -i "$RAW_DIR" \
    -o "$OUT_DIR" \
    -d "$DB_DIR" \
    -s "$SAMPLE_NAME" \
    -t 16 \
    --run-tbprofiler
</code></pre><h2>7. Methodology &amp; References</h2><p>GenoMycAnalyzer integrates specific logic and databases for high-precision analysis.</p><h3>A. Drug Resistance Prediction</h3><p>Resistance is predicted using a custom algorithm based on the <strong>WHO Catalogue of mutations in </strong><em><strong>Mycobacterium tuberculosis</strong></em><strong> complex and their association with drug resistance (2nd Edition)</strong>.</p><ul><li><p><strong>Reference:</strong> World Health Organization. (2021). <em>Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance</em>.</p></li></ul><h3>B. Lineage Classification</h3><p>Lineages are determined using specific <strong>SNP barcodes</strong> as described in:</p><ul><li><p><strong>Reference:</strong> Napier, G., et al. (2020). "Grading the quality of <em>Mycobacterium tuberculosis</em> complex lineage and sublineage typing schemes". <em>BMC Genomics</em>, 21, 897. <a href="https://pubmed.ncbi.nlm.nih.gov/33317631/" title="null">PMID: 33317631</a></p></li></ul><h3>C. Spoligotyping</h3><p>Spoligotypes are predicted using the <strong>SpoTyping</strong> tool, which utilizes a fast BLAST-based algorithm.</p><ul><li><p><strong>Reference:</strong> Xia, E., et al. (2016). "SpoTyping: fast and accurate in silico Mycobacterium spoligotyping from sequence reads". <em>Genome Medicine</em>.</p></li></ul><h3>D. Variant Annotation</h3><p>Variants called by BCFtools are annotated using <strong>SnpEff</strong> (v5.2) with the H37Rv reference database.</p><ul><li><p><strong>Reference:</strong> Cingolani, P., et al. (2012). "A program for annotating and predicting the effects of single nucleotide polymorphisms, SnpEff". <em>Fly</em>.</p></li></ul><h3>E. Comparative Analysis (TB-Profiler)</h3><p>GMA integrates <strong>TB-Profiler</strong> to provide a comparative analysis of drug resistance and lineage results, ensuring robust validation.</p><ul><li><p><strong>Reference:</strong> Phelan, J.E., et al. (2019). "Integrating standardized whole genome sequence analysis with a global Mycobacterium tuberculosis antibiotic resistance knowledgebase". <em>Genome Medicine</em>.</p></li></ul><h2>Citation</h2><p>If you use GMA in your research, please cite:</p><blockquote><p><strong>Kim et al. (2024).</strong> "GenoMycAnalyzer: a web-based tool for species and drug resistance prediction for Mycobacterium genomes". <em>BMC Genomics</em>. <a href="https://link.springer.com/article/10.1186/s12864-024-10320-3" title="null">Link</a></p></blockquote><ul><li><p><strong>GitHub:</strong> <a href="https://github.com/IRCGP-Lab/gmawgs" title="null">https://github.com/IRCGP-Lab/gmawgs</a></p></li><li><p><strong>Contact:</strong> Shyun Jung (shyun.j@gmail.com)</p></li></ul><!--EndFragment-->
</body>
</html>📘 GenoMycAnalyzer (GMA)

GenoMycAnalyzer (GMA) is a comprehensive, automated bioinformatics pipeline designed for Whole Genome Sequencing (WGS) analysis of Mycobacterium tuberculosis (MTB). It streamlines the process from raw data quality control to detailed clinical reporting, integrating multiple state-of-the-art tools and custom algorithms.

📋 Table of Contents

[Overview](https://www.google.com/search?q=%231-overview)

[Installation](https://www.google.com/search?q=%232-installation)

[Database Preparation](https://www.google.com/search?q=%233-database-preparation)

[Usage & Arguments](https://www.google.com/search?q=%234-usage--arguments)

[Output Structure & Interpretation](https://www.google.com/search?q=%235-output-structure--interpretation)

[HPC / Slurm Execution](https://www.google.com/search?q=%236-hpc--slurm-execution)

[Methodology & References](https://www.google.com/search?q=%237-methodology--references)

[Citation](https://www.google.com/search?q=%23citation)

1. Overview

GMA executes a complete workflow for MTB analysis:

Quality Control: Validates and trims raw reads using SeqKit, FastQC, and Cutadapt.

Taxonomy & Contamination Check: Identifies species and detects potential contamination using Kraken2 and Bracken.

Mapping: Aligns reads to the H37Rv reference genome (NC_000962.3) using BWA-MEM.

Variant Calling & Annotation: * Identifies SNPs and Indels using BCFtools.

Annotates variants using SnpEff (v5.2) to predict functional effects (e.g., missense, frameshift).

Spoligotyping: Predicts spoligotypes using SpoTyping.

Lineage Identification: Determines lineages based on specific SNP barcodes described in Napier et al. (2020, PMID: 33317631).

Drug Resistance Prediction:

Utilizes custom logic based on the WHO Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance, 2nd ed.

Integrates TB-Profiler results for cross-validation and comprehensive profiling.

Reporting: Generates clinical-grade PDF reports and an Integrated Excel Summary.

2. Installation

GMA is distributed as a Conda package. We recommend creating a new environment with all required channels specified.

Quick Install

Run the following command to create an environment named GMA and install the package:

# Create environment 'GMA' and install gmawgs
conda create -n GMA -c shyun -c bioconda -c conda-forge gma

# Activate environment
conda activate GMA


Verification

Check if the tool is installed correctly:

gmawgs --help


Note: SnpEff and TB-Profiler databases will be configured automatically during the post-installation process.

3. Database Preparation

Due to file size limitations, the Kraken2/Bracken Database is NOT included in the Conda package. You must prepare this database before running the pipeline.

Option A: Download Pre-built Database (Recommended)

We recommend using the "Standard" database from the [Ben Langmead Lab](https://benlangmead.github.io/aws-indexes/k2).

# 1. Create a directory for the database
mkdir -p /path/to/Kraken2_DB

# 2. Download the Standard database (e.g., Standard-16 or Standard)
wget [https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz](https://genome-idx.s3.amazonaws.com/kraken/k2_standard_20240605.tar.gz)

# 3. Extract the archive
tar -xvzf k2_standard_20240605.tar.gz -C /path/to/Kraken2_DB


4. Usage & Arguments

GMA supports Batch Mode (processing all files in a directory sequentially) and Single Sample Mode (ideal for HPC Job Arrays).

Basic Command (Batch Mode)

Process all paired-end FastQ files (_R1/_R2 or _1/_2) in a directory.

gmawgs \
  -i /path/to/raw_fastq_dir \
  -o /path/to/output_dir \
  -d /path/to/Kraken2_DB \
  --run-tbprofiler \
  --pdf


Full Options Example

An example using all available features, including filtering and reporting options.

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


Detailed Arguments

Essential Options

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

Execution Mode

Option

Description

Default

-j, --jobs

Number of parallel samples to process in Batch Mode.

1

-s, --sample

Single Sample Mode: Process ONLY this specific sample name (e.g., for Slurm arrays).

-

-t, --threads

Number of CPU threads per sample (applied to BWA, Samtools, etc.).

16

--summary-only

Skip analysis loop and run only the final aggregation/reporting step.

-

Analysis Modules

Option

Description

--run-tbprofiler

Run TB-Profiler for drug resistance and lineage confirmation.

-c, --consequence

Merge sequential SNPs (MNVs) for accurate annotation (on/off).

--nextseq

Enable NextSeq-specific quality trimming (poly-G tail removal).

Reporting & Filtering

Option

Description

--pdf

Generate individual PDF clinical reports for each sample.

--merge-reports

Merge TB-Profiler results into the final GMA summary table.

--all-columns

Output ALL available columns in the summary (Detailed mapping stats, etc.).

--min-vaf

Minimum Variant Allele Frequency (%) to report (e.g., 10).

--max-who-group

Maximum WHO confidence group to report (e.g., 2 for Group 1&2 only).

5. Output Structure & Interpretation

GMA generates a comprehensive directory structure containing intermediate and final results.

Output_Directory/
├── 1_fastq_validate/          # SeqKit validation logs
├── 2_Filtered_Fastq/          # Quality trimmed FastQ files (Cutadapt)
├── 3_fastqc/                  # FastQC reports (Pre/Post trimming)
├── 4_Aligned_Bams/            # BAM files (Sorted, MarkDup, Indexed)
├── 5_QC/                      # Mapping statistics (Depth, Coverage, MAPQ)
├── 6_Variant_Call/            # VCF files & SnpEff Annotations
│   ├── {Sample}.vcf           # Raw VCF
│   ├── {Sample}_filtered.vcf  # Quality filtered VCF
│   └── {Sample}.ann.tsv       # SnpEff annotated tabular variants
├── 7_spoligotyping/           # SpoTyping output files
├── 8_Kraken2/                 # Taxonomy classification (Report & Bracken)
├── 9_TBProfiler/              # TB-Profiler output (JSON, Text, VCF)
├── Reports_PDF/               # [Final] Clinical PDF Reports
├── processing_failures.log    # Log of failed samples
└── GMA_{BatchID}.Integrated_Report.xlsx  # [Final] Master Summary File


Key Result Files Description

1. Integrated Report (.xlsx)

A single Excel file summarizing the entire batch.

General Info: Sample ID, Species, Reads count, Mapping Depth.

Genotyping: Main Lineage, Sub-lineage (SNP-based), Spoligotype.

Drug Resistance (gDST): Phenotype prediction (R/S) for 1st/2nd line drugs.

Mutations: Detailed list of resistance-conferring mutations detected.

2. Variant Files (6_Variant_Call/)

{Sample}_filtered.vcf: The standard VCF file containing high-quality variants filtered by depth and quality scores. Use this for phylogenetic analysis.

{Sample}.ann.tsv: A tab-separated file derived from SnpEff. It contains detailed annotation for each variant, including:

Gene: The affected gene name (e.g., katG, rpoB).

HGVS.p / HGVS.c: Protein and DNA level changes.

Effect: Variant effect (e.g., missense_variant).

WHO Group: Confidence level of association with drug resistance (Group 1-5).

3. Clinical PDF Report (Reports_PDF/)

A printable report designed for clinical use, highlighting:

Species & Lineage information.

Drug Susceptibility Profile (Resistant/Susceptible).

Detected mutations with VAF (Variant Allele Frequency) and WHO grading.

Large deletions in resistance-associated genes.

6. HPC / Slurm Execution

For analyzing large datasets on an HPC cluster, use Slurm Job Arrays to distribute the workload.

Example Submission Script (submit_gma.sh)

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
    # Find valid input files
    find "$RAW_DIR" -maxdepth 1 \( -name "*_R1*.gz" -o -name "*_1.fastq.gz" -o -name "*_1.fq.gz" \) > sample_list.txt
    FILE_CNT=$(wc -l < sample_list.txt)
    
    # Submit array job (e.g., 20 concurrent jobs)
    sbatch --array=1-${FILE_CNT}%20 $0
    exit 0
fi

# 4. Run GMA for Single Sample
SAMPLE_FILE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" sample_list.txt)
BASENAME=$(basename "$SAMPLE_FILE")
# Robust Sample Name Extraction
SAMPLE_NAME=$(echo "$BASENAME" | sed -E 's/_R1(_[0-9]+)?\.(fastq|fq)\.gz$//' | sed -E 's/_1\.(fastq|fq)\.gz$//')

gmawgs \
    -i "$RAW_DIR" \
    -o "$OUT_DIR" \
    -d "$DB_DIR" \
    -s "$SAMPLE_NAME" \
    -t 16 \
    --run-tbprofiler


7. Methodology & References

GenoMycAnalyzer integrates specific logic and databases for high-precision analysis.

A. Drug Resistance Prediction

Resistance is predicted using a custom algorithm based on the WHO Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance (2nd Edition).

Reference: World Health Organization. (2021). Catalogue of mutations in Mycobacterium tuberculosis complex and their association with drug resistance.

B. Lineage Classification

Lineages are determined using specific SNP barcodes as described in:

Reference: Napier, G., et al. (2020). "Grading the quality of Mycobacterium tuberculosis complex lineage and sublineage typing schemes". BMC Genomics, 21, 897. [PMID: 33317631](https://pubmed.ncbi.nlm.nih.gov/33317631/)

C. Spoligotyping

Spoligotypes are predicted using the SpoTyping tool, which utilizes a fast BLAST-based algorithm.

Reference: Xia, E., et al. (2016). "SpoTyping: fast and accurate in silico Mycobacterium spoligotyping from sequence reads". Genome Medicine.

D. Variant Annotation

Variants called by BCFtools are annotated using SnpEff (v5.2) with the H37Rv reference database.

Reference: Cingolani, P., et al. (2012). "A program for annotating and predicting the effects of single nucleotide polymorphisms, SnpEff". Fly.

E. Comparative Analysis (TB-Profiler)

GMA integrates TB-Profiler to provide a comparative analysis of drug resistance and lineage results, ensuring robust validation.

Reference: Phelan, J.E., et al. (2019). "Integrating standardized whole genome sequence analysis with a global Mycobacterium tuberculosis antibiotic resistance knowledgebase". Genome Medicine.

Citation

If you use GMA in your research, please cite:

Kim et al. (2024). "GenoMycAnalyzer: a web-based tool for species and drug resistance prediction for Mycobacterium genomes". BMC Genomics. [Link](https://link.springer.com/article/10.1186/s12864-024-10320-3)

GitHub: https://github.com/IRCGP-Lab/gmawgs

Contact: Shyun Jung (shyun.j@gmail.com)