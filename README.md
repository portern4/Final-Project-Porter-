# BRCA1 & TP53 Cross-Species Evolutionary Comparison

## Overview
This project analyzes BRCA1 and TP53 protein sequences across five species (Human, Mouse, *C. elegans*, Chicken, and Naked mole-rat) to compare sequence lengths, molecular weights, phylogenetic relationships, and pairwise evolutionary distances, testing whether both tumor suppressors show coupled rates of evolutionary divergence.

## Repository Contents
* ReadMe: Project overview, setup instructions, and guide to the files in this repository.
* **Python Code (`Python Code.ipynb`)**: Parses FASTA files, cleans protein sequences, calculates sequence lengths and molecular weights (Da and kDa), merges species summaries, and runs assertion checks.
* **R Code (`R Code.R`)**: Reads FASTA sequences (`Biostrings`), aligns sequences with ClustalW (`msa`), computes `LG` maximum-likelihood evolutionary distances (`phangorn`), generates Neighbor-Joining trees (`ape`) and distance heatmaps (`pheatmap`), and runs Spearman correlation and Mantel tests.
* **Data Files (`BRCA1.fasta.txt`, `TP53.fasta.txt`)**: UniProt amino acid FASTA sequence files for the five species used to run and test the code.

## Needed Input Files
Place both UniProt FASTA sequence files in the same working directory as the scripts before running the code:
* `BRCA1.fasta.txt`
* `TP53.fasta.txt`

## Dependencies

### R 
Install the required packages before running the R Script: 
* `BiocManager`
* `msa`
* `phangorn`
* `ape`
* `pheatmap`
* `BioStrings`

### Python
Install the required packages before running the Python script:
* `biopython` (`Bio.SeqIO`, `Bio.SeqUtils`)
* `pandas`

```bash
pip install biopython pandas


