**Main Tasks:**

1. Select a valid and useful dataset
2. Data Cleaning
3. Normalization

**Selecting Dataset:**

- I searched for a series of type "Expression profiling by high throughput sequencing" of Homo Sapiens
- I specified the BRCA1 gene (Its part of my BCB430Y project, so I wanted to build on my pre-existing foundation)
- [GSE158890](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE158890)
- Transcriptome analysis using Quant-RNAseq after NPM1 or HIF-1α silencing under normoxia or Hypoxia

**Data Cleaning:**
- Referencing lecture slides/content from L.3 & 4, I retrieved the GEO description and other parameters of my dataset
- After accessing the expression data and summarized gene counts, I filtered out the genes that only appear only once or less, and adjusted the count-per-million to reflect the studies sample size, 10
- This resulted in an effective decrease in the number of genes being analyzed from 56k to about 10k

**Interpretation:**
- My analysis is included on the file here: [Report](https://github.com/bcb420-2022/Daniel_Heydari/blob/main/BCB420A1_DHeydari.html)