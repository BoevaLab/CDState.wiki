# CDState

**CDState** is an unsupervised deconvolution method for tumor bulk RNA‑sequencing data that identifies transcriptional cell states of malignant cells and estimates their proportions across samples. without the need for reference data.

***


<img width="751" height="295" alt="cdstate" src="https://github.com/user-attachments/assets/09a9f523-af31-44cb-b5f2-30b6ff3dbbd5" />

CDState takes as input a normalized bulk RNA‑seq expression matrix **(X)** and tumor purity estimates, and returns (1) gene expression profiles of inferred cell states **(W)**, (2) their sample-wise proportions **(H)**, and (3) an assignment of each state to the malignant (MAL) or tumor microenvironment (TME) compartment.


