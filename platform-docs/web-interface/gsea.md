---
description: >-
  Find the pathways and functional categories enriched in a ranked list of
  disease-associated targets or in your own gene list
---

# Gene set enrichment analysis (GSEA)

{% hint style="warning" %}
GSEA is an **alpha** feature under active development. Results, options and gene set libraries may change. All feedback is welcome in the [Open Targets Community](https://community.opentargets.org).
{% endhint %}

Gene set enrichment analysis (GSEA) is one of the Platform's **Analysis tools**. It identifies the biological pathways and functional categories that are over-represented in a ranked list of genes, such as the targets associated with a disease or phenotype. For each gene set, the analysis tests whether its genes are concentrated at the top of the ranked list.

## Key terms

* **Gene set**: a group of genes that share a pathway, function or protein class, such as a Reactome pathway or a GO term.
* **Gene set library**: the gene sets from one source, such as Reactome (see [Gene set libraries](#gene-set-libraries)).
* **Enrichment score (ES)**: how strongly the genes of a gene set are concentrated at the top of the ranked list (see [How GSEA works](#how-gsea-works)).
* **Normalised enrichment score (NES)**: the ES adjusted for the size of the gene set, so that gene sets of different sizes can be compared.
* **P-value**: the chance of an ES at least this large for one gene set if its genes were placed at random in the list.
* **False discovery rate (FDR)**: the p-value corrected for testing many gene sets at once.
* **Leading edge genes**: the genes of a gene set ranked at or above the point where the ES is reached. They drive the enrichment signal.

## Running an analysis

You can run GSEA in two ways.

### From an associations page

1. Open the [Associations on the Fly](associations-on-the-fly.md) page of a disease or phenotype, and adjust the filters and data source weights if needed.
2. Click the **Analysis** button and select **Gene set enrichment analysis (GSEA)**.
3. Select a gene set library (see [Gene set libraries](#gene-set-libraries)).
4. Choose the ranked list of genes:
   * **List from Association Page**: the associated targets, ranked by their association score, with the current filters and weights applied
   * **Uploaded List of Genes**: only the targets from a list you [uploaded](associations-on-the-fly.md#upload-functionality) to the associations page
   * **Pinned List of Genes**: only the targets you pinned in the associations table
5. Click **Run Gene Set Enrichment Analysis**.

### From the GSEA page

The **GSEA Analysis** page, available from the main menu, runs the analysis on your own ranked gene list. Paste the list, or upload a `.txt` or `.tsv` file, with one gene symbol and its score per line, separated by a tab or a space (comma-separated files are not read):

```
BRCA1	0.95
TP53	0.82
EGFR	0.74
```

Then select a gene set library and run the analysis.

Genes can be given by approved symbol (e.g. `BRCA1`), Ensembl gene ID (e.g. `ENSG00000012048`), or a previous symbol that belongs to a single target. Genes that don't match a Platform target are ignored, and a gene listed more than once is analysed once. Longer lists give the analysis more power: we recommend at least 500 genes.

## Gene set libraries

The gene sets come from the [`gene_sets`](../data-access/datasets.md) dataset, which holds 24,439 gene sets built from three hierarchies:

* **Gene Ontology**: one gene set per GO term, in three libraries: Biological Process (GO:BP), Cellular Component (GO:CC) and Molecular Function (GO:MF)[5]
* **Reactome**: one gene set per Reactome pathway[4]
* **ChEMBL Target Class**: one gene set per ChEMBL protein class[6]

Each gene set holds the targets annotated to the term or to any of its descendants in the hierarchy (for GO, through `is_a` and `part_of` relations within the same GO aspect; for Reactome, through sub-pathways; for ChEMBL, through subclasses), and keeps its parent terms. The `gene_sets` dataset is available from the [downloads page](https://platform.opentargets.org/downloads) (columns `id`, `label`, `source`, `category`, `parentIds` and `entityIds`), so you can use the same gene sets in your own analyses.

{% hint style="info" %}
Running several libraries is recommended: each gives a different view of the same biology, and results that agree across libraries are more robust[3]. Reactome gives detailed pathways, GO gives broader functional context, and ChEMBL Target Class shows the protein families relevant to drug discovery.
{% endhint %}

## Method

The analysis is a pre-ranked GSEA[2] run with [blitzGSEA](https://github.com/MaayanLab/blitzgsea)[1], which estimates p-values by fitting the null distribution of enrichment scores with a gamma model, so that many gene sets can be tested quickly.

Genes are ranked by their score: the association score when you start from an associations page, or your own scores on the GSEA page. The background is every gene in the selected library: library genes that are not in your list are added with a score of 0, in a fixed random order. Gene sets with fewer than 5 or more than 4,000 genes are not tested. The Platform shows gene sets enriched at the top of the ranking (positive NES); the API can also return those enriched at the bottom, or both. P-values are corrected for multiple testing with the Benjamini–Hochberg false discovery rate.

The analysis uses a fixed random seed, so the same list and library give the same results within a Platform release. Results can change between releases, as the gene sets and target annotations are updated.

## Results

When the analysis completes, the results can be explored in four views:

* **Table**: one row per gene set, with the normalised enrichment score (NES), the enrichment score (ES), the nominal p-value, the false discovery rate (FDR), the number of genes in the gene set (**Pathway Size**), the number of input genes found in it (**Overlapping Genes**) and the **Leading Edge Genes**, the subset of genes that contribute most to the enrichment signal. The table can be exported.
* **Tree view**: the enriched gene sets arranged in their hierarchy.
* **Sunburst**: the hierarchy as a sunburst chart, which shows where you are in the hierarchy and gives more information on hover. You can filter it by name or identifier, category, p-value and FDR.
* **Network**: an enrichment map, where gene sets are linked when they share genes, so that related pathways group together. Links are weighted by the overlap coefficient, |A ∩ B| / min(|A|, |B|), so a small gene set contained in a larger one still counts as closely related. Click a gene set to see its genes, or a link to see the genes two gene sets share. You can copy these genes, or open them on the disease's associations page to explore their evidence.

If fewer than 25 of the input genes are found in the selected library, a warning is shown, because the results may be less reliable.

Your analysis runs are listed in a sidebar, so you can go back to an earlier run in the same browser session or start a new analysis.

<figure><img src="../.gitbook/assets/gsea-form.png" alt="GSEA analysis form" width="375"><figcaption><p>GSEA analysis form</p></figcaption></figure>

<figure><img src="../.gitbook/assets/gsea-results-table.png" alt="GSEA results: table view" width="375"><figcaption><p>GSEA results: table view</p></figcaption></figure>

<figure><img src="../.gitbook/assets/gsea-results-network.png" alt="GSEA results: network view" width="375"><figcaption><p>GSEA results: network view</p></figcaption></figure>

## Interpreting the results

### How GSEA works

GSEA walks down the ranked list from the top. For each gene set, a running score goes up at each gene in the set and down at each gene that isn't. The enrichment score (ES) is the largest deviation of this running score from zero: it's high when the genes of the set cluster near the top of the list[2].

### Reading the metrics

* **Start with the FDR.** The Platform marks gene sets with FDR < 0.05 as significant. For exploratory work, the original GSEA authors suggest FDR < 0.25[2]: treat these results as hypotheses to follow up.
* **Then look at the NES.** A higher NES means a stronger enrichment. The tree view highlights gene sets with |NES| > 1.5.
* **Follow up the leading edge genes.** They are the core of the enrichment signal, and good candidates for further investigation.

These thresholds are guidelines, not strict cut-offs. Take into account the biology, the size of the gene sets and how many gene sets were tested.

## References

1. Lachmann, A., Xie, Z., & Ma'ayan, A. (2022). blitzGSEA: efficient computation of gene set enrichment analysis through gamma distribution approximation. *Bioinformatics*, 38(8), 2356–2357.
2. Subramanian, A. et al. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. *PNAS*, 102(43), 15545–15550.
3. Reimand, J. et al. (2019). Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. *Nature Protocols*, 14, 482–517.
4. Jassal, B. et al. (2020). The Reactome pathway knowledgebase. *Nucleic Acids Research*, 48(D1), D498–D503.
5. The Gene Ontology Consortium. (2026). The Gene Ontology knowledgebase in 2026. *Nucleic Acids Research*, 54(D1), D1779–D1792.
6. Zdrazil, B. et al. (2024). The ChEMBL Database in 2023: a drug discovery platform spanning multiple bioactivity data types and time periods. *Nucleic Acids Research*, 52(D1), D1180–D1192.
