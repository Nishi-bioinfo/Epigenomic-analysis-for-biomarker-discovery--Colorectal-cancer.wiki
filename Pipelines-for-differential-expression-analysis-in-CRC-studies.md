Pipelines for differential expression (DE) analysis in colorectal cancer (CRC) generally follow a common multi-step workflow designed to identify genes with significant expression differences between cancer and control or between different CRC conditions.

Key steps in these pipelines include:

1. Data Preprocessing and Quality Control: Raw RNA-seq or microarray data are cleaned, checked for quality, and filtered to remove low-quality or lowly expressed genes.

2. Normalization: Data normalization adjusts for sequencing depth and other technical variations, ensuring comparability between samples. Common normalization methods include TMM (trimmed mean of M-values), VSN (variance stabilization normalization), log-quantile normalization, and voom.

3. Statistical Modeling for DE: Models are applied to normalized or raw count data to test for significant expression differences. Popular tools include:

 >*  DESeq2: Uses negative binomial distribution modeling for count data, suitable for datasets with varying sizes.

 >*  edgeR: Also models count data with a negative binomial but offers robust dispersion estimation.

 >*  Limma: Typically used with microarray or voom-transformed RNA-seq data, applies linear modeling.

4. Multiple Testing Correction: Adjustments like false discovery rate (FDR) control the false positives in gene identification.

5. Filtering DEGs: Genes are selected based on statistical significance (adjusted p-value) and expression fold change cutoffs, often log2 fold change >1 or < -1.

6. Functional Enrichment and Pathway Analysis: Identified DE genes undergo pathway and gene ontology analyses to interpret biological significance.

7. Visualization: Results are visualized through volcano plots, MA plots, heatmaps, etc., to explore expression patterns and key candidates visually.

Some pipelines combine and compare multiple normalization and DE analysis methods to ensure robust and reproducible results. For example, using combinations of TMM, VSN, voom normalizations with DESeq2, edgeR, and Limma enhances confidence in findings. These pipelines are implemented using workflow management systems like Nextflow or Snakemake to handle complex analyses systematically.

In CRC studies, these pipelines enable discovery of biomarkers, molecular pathways, and therapeutic targets relevant to disease progression and treatment response