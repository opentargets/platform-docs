---
description: Overview of the Open Targets Locus-to-Gene algorithm
---

# Locus-to-Gene (L2G)

Based on genetic and functional genomics traits, the Locus-to-Gene (L2G) machine-learning algorithm ranks the most likely causative genes at each GWAS credible set. The likelihood that a gene is causal for a particular GWAS locus is measured by the L2G score, ranging from 0 to 1.

{% hint style="warning" %}
The L2G model included in the Platform is based on the original method published by Mountjoy _et al._ Nature Genetics (2021), but contains several enhancements that can result in different performance.
{% endhint %}

## Features

📖 [Gentropy](https://opentargets.github.io/gentropy/python_api/datasets/l2g_features/_l2g_feature/)

The predictive features used by the L2G algorithm are designed to capture various genetic and genomic contexts that influence the likelihood of a gene being causal at a given GWAS credible set.&#x20;

Features are divided into five categories:&#x20;

{% tabs %}
{% tab title="Distance" %}


<table><thead><tr><th width="362.13671875">Feature Name</th><th width="355.55859375">Description</th><th width="183.2421875">Range</th></tr></thead><tbody><tr><td><code>distanceTssMean</code></td><td>Average distance between all variants in the credible set and the TSS of a gene's canonical transcript. The distance of each variant is weighted by its posterior probability</td><td>(0, 1)</td></tr><tr><td><code>distanceTssMeanNeighbourhood</code></td><td>Ratio between <code>distanceTssMean</code> for a gene and the maximum <code>distanceTssMean</code> for any given gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>distanceSentinelTss</code></td><td>Distance between the sentinel variant and the TSS of a gene's canonical transcript</td><td>(0, 1)</td></tr><tr><td><code>distanceSentinelTssNeighbourhood</code></td><td>Ratio between <code>distanceSentinelTss</code> for a gene and the maximum <code>distanceSentinelTss</code> for any given gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>distanceSentinelFootprint</code></td><td>Distance between sentinel variant and a gene's footprint</td><td>(0, 1)</td></tr><tr><td><code>distanceSentinelFootprintNeighbourhood</code></td><td>Ratio between <code>distanceSentinelFootprint</code> for a gene and the maximum <code>distanceSentinelFootprint</code> for any given gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>distanceFootprintMean</code></td><td>Average distance between all variants in the credible set and a gene's footprint. The distance of each variant is weighted by its posterior probability</td><td>(0, 1)</td></tr><tr><td><code>distanceFootprintMeanNeighbourhood</code></td><td>Ratio between <code>distanceFootprintMean</code> for a gene and the maximum <code>distanceFootprintMean</code> for any given gene in the vicinity</td><td>(0, 1)</td></tr></tbody></table>
{% endtab %}

{% tab title="Colocalisation" %}


<table><thead><tr><th width="335.04296875">Feature Name</th><th width="287.00390625">Description</th><th>Range</th></tr></thead><tbody><tr><td><code>eQtlColocClppMaximum</code></td><td>Maximum CCLP across all eQTL studies for a gene</td><td>(0, 1)</td></tr><tr><td><code>pQtlColocClppMaximum</code></td><td>Maximum CCLP across all pQTL studies for a gene</td><td>(0, 1)</td></tr><tr><td><code>sQtlColocClppMaximum</code></td><td>Maximum CCLP across all sQTL and tuQTL studies for a gene</td><td>(0, 1)</td></tr><tr><td><code>eQtlColocH4Maximum</code></td><td>Maximum H4 across all eQTL studies for a gene</td><td>(0, 1)</td></tr><tr><td><code>pQtlColocH4Maximum</code></td><td>Maximum H4 across all pQTL studies for a gene</td><td>(0, 1)</td></tr><tr><td><code>sQtlColocH4Maximum</code></td><td>Maximum H4 across all sQTL and tuQTL studies for a gene</td><td>(0, 1)</td></tr><tr><td><code>eQtlColocClppMaximumNeighbourhood</code></td><td>Ratio between <code>eQtlColocClppMaximum</code> for a gene and the maximum <code>eQtlColocClppMaximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>pQtlColocClppMaximumNeighbourhood</code></td><td>Ratio between <code>pQtlColocClppMaximum</code> for a gene and the maximum <code>pQtlColocClppMaximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>sQtlColocClppMaximumNeighbourhood</code></td><td>Ratio between <code>sQtlColocClppMaximum</code> for a gene and the maximum <code>sQtlColocClppMaximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>eQtlColocH4MaximumNeighbourhood</code></td><td>Ratio between <code>eQtlColocH4Maximum</code> for a gene and the maximum <code>eQtlColocH4Maximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>pQtlColocH4MaximumNeighbourhood</code></td><td>Ratio between <code>pQtlColocH4Maximum</code> for a gene and the maximum <code>pQtlColocH4Maximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>sQtlColocH4MaximumNeighbourhood</code></td><td>Ratio between <code>sQtlColocH4Maximum</code> for a gene and the maximum <code>sQtlColocH4Maximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>transPQtlColocH4Maximum</code></td><td>Maximum H4 colocalisation score between the GWAS locus and any trans-pQTL locus whose measured gene physically interacts with the candidate gene (via STRING, IntAct, or curated databases)</td><td>(0, 1)</td></tr><tr><td><code>transPQtlColocH4MaximumNeighbourhood</code></td><td>Ratio between <code>transPQtlColocH4Maximum</code> for a gene and the maximum <code>transPQtlColocH4Maximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr></tbody></table>


{% endtab %}

{% tab title="Variant Effect" %}


<table><thead><tr><th width="233.84765625">Feature Name</th><th width="384.11328125">Description</th><th>Range</th></tr></thead><tbody><tr><td><code>vepMaximum</code></td><td>Maximum VEP score across all variants in the credible set</td><td>(0, 1)</td></tr><tr><td><code>vepMaximumNeighbourhood</code></td><td>Ratio between <code>vepMaximum</code> for a gene and the maximum <code>vepMaximum</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr><tr><td><code>vepMean</code></td><td>Average VEP score between all variants in the credible set and a gene's footprint. The score of each variant is weighted by its posterior probability</td><td>(0, 1)</td></tr><tr><td><code>vepMeanNeighbourhood</code></td><td>Ratio between <code>vepMean</code> for a gene and the maximum <code>vepMean</code> for any protein-coding gene in the vicinity</td><td>(0, 1)</td></tr></tbody></table>


{% endtab %}

{% tab title="Other" %}
<table><thead><tr><th>Feature Name</th><th width="491.48046875">Description</th><th>Range</th></tr></thead><tbody><tr><td><code>geneCount500kb</code></td><td>Number of genes 250kb up- and down-stream the sentinel variant of a credible set</td><td>(0, 60000)</td></tr><tr><td><code>proteinGeneCount500kb</code></td><td>Number of protein-coding genes 250kb up- and down-stream the sentinel variant of a credible set</td><td>(0, 60000)</td></tr><tr><td><code>credibleSetConfidence</code></td><td>Degree of confidence we assign to the credible set definition based on the <a href="../credible-set.md#credible-set-confidence">credible set confidence</a> level: 1 when fine-mapped with SuSiE using in-sample LD (level 4); 0.75 when fine-mapped with SuSiE using out-of-sample LD (level 3); 0.5 when fine-mapped with PICS and the locus is based on the analysis of summary statistics (level 2); 0.25 when fine-mapped with PICS and the locus was reported as a top hit according to the GWAS Catalog (level 1)</td><td>(0, 1)</td></tr></tbody></table>


{% endtab %}

{% tab title="EnhancerToGene" %}
| Feature Name         | Description                                                                                                                                                                     | Range |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| e2gMean              | Sum of the highest rE2G interaction score between regulatory region-gene and credible set overlap weighted by variant posterior probability and aggregated over gene and locus. | (0,1) |
| e2gMeanNeighbourhood | Ratio between `e2gMean` for a gene and the maximum `e2gMean` for any gene in the vicinity.                                                                                      | (0,1) |
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**Neighbourhood features**

While some features are computed independently for each gene, others reflect the comparative relative context of a given gene compared to the other genes in the neighbourhood (+/- 500,000bp).&#x20;
{% endhint %}

{% hint style="info" %}
For a more detailed description of how each feature is computed, see [the L2G Feature documentation](https://opentargets.github.io/gentropy/python_api/datasets/l2g_features/_l2g_feature/).
{% endhint %}

## Training set

The L2G model is trained based on prior knowledge of gene-trait associations collated from different sources, to later bring representative credible sets supporting that association. The next steps describe the methodology to compose the training set:

#### **Effector gene list**

The **effector gene list (EGL)** represents the set of biologically validated gene-trait associations: disease–gene pairs with strong independent evidence that the gene causes the disease. The EGL and the training set are rebuilt in every release from that release's data. The EGL is derived from several sources:

1. Manually curated [gold standards](https://github.com/opentargets/genetics-gold-standards) (“medium” and “high” confidence) from OTG 22.10, with updated disease identifiers.
2. Gene-indication pairs for the targets of approved drugs, from the [clinical precedence](../evidence.md) evidence of the same Open Targets Platform release (approved or pre-approval clinical stage).
3. Gene-disease or phenotype pairs with evidence score ≥ 0.91 from [ClinVar](https://platform-docs.opentargets.org/evidence#clinvar), [Genomics England PanelApp](https://platform-docs.opentargets.org/evidence#genomics-england-panelapp), [ClinGen](https://platform-docs.opentargets.org/evidence#clingen), [Gene2Phenotype](https://platform-docs.opentargets.org/evidence#gene2phenotype), [Orphanet](https://platform-docs.opentargets.org/evidence#orphanet) and [UniProt](https://platform-docs.opentargets.org/evidence#uniprot-variants) (variants and literature) from the same Open Targets Platform release.

To ensure the uniqueness of gene-disease pairs, the combined list is de-duplicated.

#### **Positives**

The training set is built from the GWAS credible sets that include an EGL gene in their neighbourhood. A gene is a positive when it is an EGL gene for a disease of the credible set's study. The labels are then cleaned to reduce noise and leakage:

1. Only credible sets flagged as [replicated in an independent study](../credible-set.md#quality-control-flags) are used. We added this criterion to reduce the chance of false positives among the credible sets.
2. Only protein-coding genes.
3. Credible sets with more than two positives are removed.
4. Known effector genes located 500 kb or more from the lead variant of the credible set are excluded from the positives.
5. When several credible sets for the same disease have the same lead variant, the same positive genes and the same feature values, only one of them is kept.

#### **Negatives**

All other protein-coding genes in the credible set neighbourhood are classified as negatives as long as they don't have a high-confidence functional interaction (STRING score threshold of 0.8) with a positive gene in the same locus.

#### **Training and test split**

A fixed set of test genes is used in every release. A credible set goes to the test set if all of its positive genes are test genes, and to the training set if it has no test gene. Credible sets with positive genes on both sides are dropped, so no positive gene is shared between training and testing.

The labelled training set and the two splits are saved with each release in `intermediate/`: `l2g_training_set` holds the labelled set, `l2g_train_split` and `l2g_test_split` hold the splits, and `l2g_train_test_split_stats.json` holds the split counts.

#### **Repeated credible sets**

The same association is often fine-mapped in many studies, so the training set can contain many near-identical credible sets for the same association. Each credible set is assigned to an association unit (its lead variant and positive genes), and credible sets are weighted during training by min(1, √(5 / n)), where n is the number of credible sets in the unit. Units of up to five credible sets keep their full weight, and larger units are gently down-weighted: in a unit of 20 credible sets, each one has a weight of 0.5.

## The L2G model

📖 [Gentropy](https://opentargets.github.io/gentropy/python_api/methods/l2g/model/)

The Locus-to-Gene model is trained for every data release using the training set and feature matrix. Similarly to Mountjoy _et al._, the model is a gradient-boosting classifier, implemented with [XGBoost](https://xgboost.readthedocs.io/). The hyperparameters are fixed and pinned for each release; there is no cross-validation or hyperparameter tuning. The model is first trained on the training split and evaluated on the predefined held-out test split (see [Training and test split](#training-and-test-split)). The test results are saved with the model in `etc/model/locus_to_gene_model/metrics.json`: average precision, AUROC, precision, recall and confusion counts, each reported unweighted, with the training weights, and with each association counted once. The model is then retrained on the full labelled set (training and test together) and used for the release. It is saved in the same folder as `classifier.skops`.

{% embed url="https://huggingface.co/opentargets/locus_to_gene" %}


{% hint style="info" %}
The L2G model will be updated in each release to include new features and/or fixes. You should expect some variation in the prediction scores with each release.
{% endhint %}

## L2G predictions

📖 [Gentropy](https://opentargets.github.io/gentropy/python_api/datasets/l2g_prediction/)

The trained L2G model is applied to every GWAS credible set in the Open Targets Platform. All predictions below 0.05 are filtered out and feature contributions are added using SHAP analysis as described [here](../credible-set.md#explaining-l2g-predictions). These results feature as Target-Disease evidence, as well as L2G annotation for every credible set in the Platform.&#x20;

{% hint style="info" %}
**Interpreting L2G scores**

The L2G score is the probability, predicted by the model, that a gene is the effector gene of a credible set. Because the model learns from known effector genes (curated gold standards, targets of approved drugs and rare-disease genes) at replicated credible sets, a high score indicates that the gene's features at the locus resemble those of known effector genes. Scores are most informative when comparing genes within the same credible set, and they can change between releases as the training set and the data change.
{% endhint %}

{% hint style="info" %}
&#x20;The **GWAS Associations** evidence set is constructed based on GWAS credible sets linking to a protein-coding gene with an L2G score higher than 0.05.
{% endhint %}

### Reference

Mountjoy, E., Schmidt, E.M., Carmona, M. et al. [An open approach to systematically prioritize causal variants and genes at all published human GWAS trait-associated loci.](https://www.nature.com/articles/s41588-021-00945-5) Nat Genet 53, 1527–1533 (2021)
