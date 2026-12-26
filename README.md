# NGS Quality Control (FastQC + MultiQC)

Quality control of Illumina paired-end sequencing reads using FastQC and MultiQC on Linux (WSL Ubuntu).

## Dataset
- Public data from ENA: SRR11542244 (SARS-CoV-2, Illumina iSeq 100, paired-end)
- Files: SRR11542244_1.fastq.gz and SRR11542244_2.fastq.gz (raw reads are not uploaded to this repo)

## Tools
- FastQC 0.12.1
- MultiQC 1.35

## Workflow
1. Download paired-end FASTQ files from ENA using wget
2. Run FastQC on both files
3. Combine the reports with MultiQC

## Folder structure
- data/ : raw FASTQ files (ignored by git)
- results/fastqc/ : individual FastQC reports
- results/multiqc/ : combined MultiQC report (multiqc_report.html)

## Key findings
- Mean Phred quality is about 15-18 across all positions, below Q20, and declines toward the 3' end.
- Forward (_1) and reverse (_2) reads show very similar quality profiles.
- Per base sequence content shows minor composition bias in the first ~10 bases, typical of library preparation, and stabilizes afterwards.
- Conclusion: this dataset needs quality trimming (e.g., fastp or Trimmomatic) before downstream analysis such as variant calling.
