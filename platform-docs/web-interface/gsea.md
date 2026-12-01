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

## Running an analysis

You can run GSEA in two ways.

### From an associations page

1. Open the [Associations on the Fly](associations-on-the-fly.md) page of a disease or phenotype, and adjust the filters and data source weights if needed.
2. Click the **Analysis** button and select **Gene set enrichment analysis (GSEA)**.
3. Select a gene set library (see [Gene set libraries](#gene-set-libraries)).
4. Choose the ranked list of genes:
   * **List from Association Page**: the associated targets, ranked by their association score, with the current filters and weights applied (up to the top 3,000 targets)
   * **Uploaded List of Genes**: only the targets from a list you [uploaded](associations-on-the-fly.md#upload-functionality) to the associations page
   * **Pinned List of Genes**: only the targets you pinned in the associations table
5. Click **Run Gene Set Enrichment Analysis**.

### From the GSEA page

The **GSEA Analysis** page, available from the main menu, runs the analysis on your own ranked gene list. Paste the list, or upload a `.txt` file, with one gene symbol and its score per line, separated by a tab:

```
BRCA1	0.95
TP53	0.82
EGFR	0.74
```

Then select a gene set library and run the analysis.

## Gene set libraries

The gene sets come from the [`gene_sets`](../data-access/datasets.md) dataset, which holds 24,439 gene sets built from three hierarchies:

* **Gene Ontology**: one gene set per GO term, in three libraries: Biological Process (GO:BP), Cellular Component (GO:CC) and Molecular Function (GO:MF)
* **Reactome**: one gene set per Reactome pathway
* **ChEMBL Target Class**: one gene set per ChEMBL protein class

Each gene set holds the targets annotated to the term or to any of its descendants in the hierarchy, and keeps its parent terms. The `gene_sets` dataset is available from the [downloads page](https://platform.opentargets.org/downloads) (columns `id`, `label`, `source`, `category`, `parentIds` and `entityIds`), so you can use the same gene sets in your own analyses.

## Method

The analysis is a pre-ranked GSEA run with [blitzGSEA](https://github.com/MaayanLab/blitzgsea). Targets are ranked by their association score, and targets in the library that are not in your list are added with a score of 0. By default, the results show gene sets enriched at the top of the ranking (positive NES); you can also show gene sets enriched at the bottom, or both. P-values are corrected for multiple testing with the Benjamini–Hochberg false discovery rate.

## Results

When the analysis completes, the results can be explored in four views:

* **Table**: one row per gene set, with the normalised enrichment score (NES), the enrichment score (ES), the nominal p-value, the false discovery rate (FDR), the number of genes in the gene set (**Pathway Size**), the number of input genes found in it (**Overlapping Genes**) and the **Leading Edge Genes**, the subset of genes that contribute most to the enrichment signal. The table can be exported.
* **Tree view**: the enriched gene sets arranged in their hierarchy.
* **Sunburst**: the hierarchy as a sunburst chart, which shows where you are in the hierarchy and gives more information on hover. You can filter it by name or identifier, category, p-value and FDR.
* **Network**: an enrichment map, where gene sets are linked when they share genes, so that related pathways group together. Click a gene set to see its genes, or a link to see the genes two gene sets share. You can copy these genes, or open them on the disease's associations page to explore their evidence.

If fewer than 25 of the input genes are found in the selected library, a warning is shown, because the results may be less reliable.

Your analysis runs are listed in a sidebar, so you can go back to an earlier run in the same browser session or start a new analysis.

<figure><img src="../.gitbook/assets/gsea-form.png" alt="GSEA analysis form" width="375"><figcaption><p>GSEA analysis form</p></figcaption></figure>

<figure><img src="../.gitbook/assets/gsea-results-table.png" alt="GSEA results: table view" width="375"><figcaption><p>GSEA results: table view</p></figcaption></figure>

<figure><img src="../.gitbook/assets/gsea-results-network.png" alt="GSEA results: network view" width="375"><figcaption><p>GSEA results: network view</p></figcaption></figure>
