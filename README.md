# Electric-field-guided DNA data storage chip

> **Code for:** Lim D, Kang T, Lee W, Haider Z, Noh S, Yu M, Huang XC, Eun HS, **Song Y**. "Electric field–guided random-access DNA data storage." *Science Advances* **12**(23), eaee4328 (2026).
> DOI: [https://doi.org/10.1126/sciadv.aee4328](https://doi.org/10.1126/sciadv.aee4328)
> Lab: [Bioelectronics & Biooptics Lab](https://bbl.stdbioelec.com) · [Standard Bioelectronics](https://stdbioelec.com)

## About the paper

The paper presents an electric field-guided DNA pool elongation system for DNA data storage. An electric field-driven DNA memory chip combines immobilization (encoding) with reusable synthesis-based access, so that position-specific primer hybridization and elongation can be performed at room temperature. This repository contains the MATLAB scripts used to process the FASTQ sequencing data (read assembly, primer matching, quality analysis) and to encode and decode the stored data.

## How to cite

If you use this code, please cite the paper:

```bibtex
@article{lim2026electric,
  title   = {Electric field--guided random-access {DNA} data storage},
  author  = {Lim, Doyeon and Kang, Taeseok and Lee, Wonjin and Haider, Zeeshan and Noh, Seunghwan and Yu, Minsang and Huang, Xiaohua C. and Eun, Hyuk Soo and Song, Youngjun},
  journal = {Science Advances},
  volume  = {12},
  number  = {23},
  pages   = {eaee4328},
  year    = {2026},
  doi     = {10.1126/sciadv.aee4328},
  url     = {https://doi.org/10.1126/sciadv.aee4328}
}
```

---

## All MATLAB files

This repository contains a MATLAB script for processing DNA sequences from FASTQ files. It performs sequence assembly, quality score analysis, and includes functionalities for handling oligonucleotide data.

---

## 1. System Requirements

### 1.1 Software Dependencies and Operating Systems
- **MATLAB**: R2021b or R2023a
- **Bioinformatics Toolbox** for MATLAB (required for FASTQ file processing)

### 1.2 Versions the Software Has Been Tested On
- MATLAB R2021b on Windows 10 Pro
- MATLAB R2021b on macOS Sonoma 14.7

### 1.3 Required Non-Standard Hardware
- Standard desktop or laptop with minimum 8 GB RAM.
- No additional hardware is required. 

---

## 2. Installation Guide

### 2.1 Instructions
1. Clone this repository to your local machine:
git clone https://github.com/bioelectronicsbiooptics/Liquid-DNA-Drive-System/blob/main
2. Ensure MATLAB and Bioinformatics Toolbox are installed.
3. Open the script file fastq_analysis_2.m in MATLAB.

### 2.2 Typical Install Time
- Approximately 2-3 minutes on a standard desktop computer.

---

## 3. Demo

### 3.1 Instructions to Run on Data
1. Prepare two FASTQ files (e.g., R1.fastq and R2.fastq) in the same directory as the script.
2. Modify the script to include your file names:

[~, S1, Q1] = fastqread('R1.fastq'); 
[~, S2, Q2] = fastqread('R2.fastq'); 

3. Run the script in MATLAB.

### 3.2 Expected Output
- Assembled sequences stored in variables S1S and S1Q.
- Visualization of the histogram graph for sequences with length trimming.
- Visualization the nucleotide proportion at each position with primer matching, quality trimming, length trimming.

### 3.3 Expected fun time for demo on a “normal” desktop computer
- Approximately 10-20 minutes for FASTQ files on a standard desktop computer.

---

## 4. Instruction for Use

### 4.1 How to Run the Software on Your Data
1. Place your FASTQ files in the working directory.
2. Update the script with your FASTQ file manes.
3. Run the script in MATLAB, following any prompts (e.g., inputting sequence lengths).
