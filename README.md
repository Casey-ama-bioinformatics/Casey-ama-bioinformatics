## Hi, I'm Casey 👋
### Bioinformatics MS Student, Boston University (May 2027)

I am a Bioinformatics student with experience working with scRNA and bulk RNA-seq data in vascular and immunology research. My wet-lab background has helped me understand experimental designs and limitations. I build reproducible workflow in R, Python, and Nextflow to transform sequencing data into biological meaningful results. 

Interest: single-cell / spatial transcriptomics, reproducible workflows, multi-omics integration

### Language and Tools: 
- Bioinformatics: Nextflow, conda, HPC, scRNA-seq, bulk RNA-seq, CHiP-seq, GO enrichment
- Programming and Data Science: Python, R, Jupyter
- Statistics and Machine Learning
- Infrastructure: Linux, Bash, Docker, Singularity, Git, Github

### Featured Projects

### [Single-cell RNA-seq: Vascular and Immune Remodeling](https://github.com/Casey-ama-bioinformatics/scRNA-Sequencing-Workflow)
Documented scRNA-seq workflow for ~6,000 aortoiliac cells from diabetic (db/db) vs wild-type mice (10x Genomics): empty-droplet removal, QC, clustering, marker-based cell type annotation, endothelial subclustering, differential expression, and GO enrichment. Co-authored manuscript under review. A second project profiles ~33,000 cells from perivascular fat, bone marrow, and blood to study neutrophil maturation in a high-fat-diet model.
`R` · `Seurat` · `scRNA-seq` · `GO enrichment`

### [Bulk RNA-seq Workflow: HFD vs Lean Mouse Tissues](https://github.com/Casey-ama-bioinformatics/Bulk-RNA-Seq)
End-to-end bulk RNA-seq workflow for 16 whole-blood and perivascular adipose (PVA) samples from HFD and lean mice, run in Docker. Covers QC (FastQC), adapter trimming (Trim Galore), quantification (STAR + featureCounts, or Salmon + tximport), differential expression with DESeq2 (batch-aware design), and visualization (PCA, heatmaps, MA and volcano plots, GO enrichment).
`R` · `Docker` · `STAR` · `Salmon` · `DESeq2` · `clusterProfiler`

### Nexflow Pipeline Development 

### [RNA-seq Differential Expression Pipeline](https://github.com/Casey-ama-bioinformatics/RNAseq-differential-expression-pipeline)
Nextflow pipeline for paired-end bulk RNA-seq: FastQC → STAR → MultiQC → VERSE → counts matrix, followed by an R Markdown analysis with DESeq2, fgsea, and DAVID enrichment. Applied to a TYK2 knockout study in iPSC-derived pancreatic islets, with results compared against the published findings.
`Nextflow` · `STAR` · `DESeq2` · `fgsea` · `R Markdown`

### [Bacterial Genome Assembly Pipeline](https://github.com/Casey-ama-bioinformatics/Bacterial-Genome-Assembly-Pipeline)
Nextflow pipeline that assembles and annotates a bacterial genome from Nanopore and Illumina reads: Filtlong → Flye → Bowtie2/SAMtools → Pilon, with QC and evaluation by FastQC, QUAST, and BUSCO, and annotation by Prokka. Assembled *Alteromonas macleodii* into 1 contig (99.6% BUSCO completeness). Per-tool conda environments and stub-run testing.
`Nextflow` · `Flye` · `Pilon` · `BUSCO` · `QUAST` · `Prokka` · `conda`

### 


### Currently Working On

### Connect 
caseykho@bu.edu
