# Credible Set

## Overview

A **credible set** is a set of genetic variants near a genetic association signal that is predicted, with a specific probability, to include the causal variant for that signal. The results of the fine-mapping analysis determine this, assigning each variant in the region a posterior probability of being causal when considering the observed statistics and the population structure. The variants covering the top 95% likelihood of containing the causal variant define the credible sets in the Platform.

A credible set results from statistical analysis on a specific locus in a study. As a consequence, all credible sets are defined as:

* **Study** in which the association is reported
* **Lead variant -** Variant with the highest posterior probability in the credible set
* **Fine-mapping** method and statistics

The Platform contains every credible set resulting from [fine-mapping](gentropy/fine-mapping.md) all our [sources](gentropy/data-sources.md) after applying certain [exclusion criteria](credible-set.md#credible-set-exclusion-criteria).

{% hint style="info" %}
**Credible set identifier**

Different from other entities in the Open Targets Platform, credible sets are identified with an alphanumeric list of characters that have no semantic meaning. The identifier is the MD5 hash of the fields that define a credible set's uniqueness (study, chromosome, locus boundaries, lead variant and fine-mapping method), and it will remain the same as long as these fields haven't changed.
{% endhint %}

## Credible set data

Credible sets are published in two datasets:

* `credible_set`: one row per credible set, with its study, lead variant, locus boundaries, fine-mapping method, log Bayes factor, [confidence](credible-set.md#credible-set-confidence), purity and quality control flags.
* `credible_set_variant`: one row per credible set and variant, with the association statistics, posterior probability and effect sizes of every variant in the set (see [credible set variants](credible-set.md#credible-set-variants)).

Both datasets are joined by the credible set identifier (`credible_set.id` and `credible_set_variant.credibleSetId`).

## Credible set exclusion criteria

Credible sets fulfilling any of the next rules are excluded from the Platform:

1. The lead variant is within the MHC region (chr6:25726063-33400556)
2. The credible set is not in a [valid study](study.md#study-inclusion-criteria)
3. The lead variant is on a chromosome other than 1–22, X, Y or MT
4. There is another fine-mapped SuSiE credible set from the same region and study
5. Being a GWAS Catalog fine-mapped top hit, there are summary statistics or a GWAS Catalog credible set fine-mapped from summary statistics for the same study
6. The lead variant p-value is above the source-specific significance threshold (`Subsignificant p-value`)
7. The credible set is explained by a more significant variant in the same window or in high LD
8. The association is a composite association, or its variant information is inconsistent
9. The credible set identifier is invalid or repeated across sources, the fine-mapping method is not supported, or the lead variant has no row among the credible set variants

Variants outside the 95% coverage of their credible set are not included. Credible sets whose posterior probabilities don't sum to the expected coverage are kept, with their variants flagged.

The excluded credible sets and variants, with the reasons for exclusion, are available in the `excluded` folder of each release (see [FAQs](faqs.md)).

## Quality control flags

Credible sets and their variants carry quality control flags (`qualityControls`) that describe their provenance and quality without excluding them. These include:

* **Lead variant is replicated in an independent study.** The lead variant of the credible set is also the lead variant of a credible set on the same trait in an independent study. For GWAS, the studies must report the same diseases (or, for studies of measurements only, a shared measurement) and come from different publications, cohorts or populations. For molQTLs, the same lead must be found for the same gene in another study.
* **Trans QTL.** Every variant in a molQTL credible set is on another chromosome or more than 5 Mb from the transcription start site of the affected gene.
* **Study locus finemapped without in-sample LD reference.** The credible set was fine-mapped with an LD reference panel that doesn't come from the study samples.
* **Study locus from curated top hit.** The credible set was built from a GWAS Catalog curated association, not from summary statistics.

On the variants, flags record where the effect allele frequency and the direction of the rescaled effect come from (e.g. `Allele frequency taken from gnomAD`, `Rescaled effect derived from the conditional effect`), and data anomalies such as reported and conditional effects with opposite signs.

## Credible set confidence

Credible sets are categorised based on the fine-mapping confidence, derived from the available association data, [fine-mapping](gentropy/fine-mapping.md) framework and availability of linkage disequilibrium (LD) information for the specific study/population. The confidence is a level from 0 to 4, in descending order of confidence:

* **4**: SuSiE or SuSiE-inf fine-mapped credible set with in-sample LD
* **3**: SuSiE or SuSiE-inf fine-mapped credible set with out-of-sample LD
* **2**: PICS fine-mapped credible set extracted from summary statistics
* **1**: PICS fine-mapped credible set based on reported curated association
* **0**: Unknown confidence

The confidence levels are symbolised by 0 to 4 stars on the UI. It is important to note that this confidence does not reflect the strength of the association or the effect size.

## Credible set variants

All variants in the credible set are annotated with:

* **P-value**. Unconditioned p-value from the study when available.
* **Reported beta and standard error**. Effect size of the variant with respect to the effect (alternate) allele, as reported by the source, and its standard error.
* **Conditional beta and standard error**. Effect size from fine-mapping, conditional on the other signals in the locus (e.g. SuSiE _mu_), when the source provides it.
* **Rescaled effect size**. An absolute effect size, its standard error and its direction (+1 or -1 with respect to the effect allele) on a common scale, comparable across studies and sources: standard deviations of the trait for quantitative traits, or log odds for binary traits. See [rescaled effect size](credible-set.md#rescaled-effect-size).
* **Effect allele frequency**. From the study when reported, otherwise from gnomAD for the study populations.
* **Sample size** of the association.
* **LD (r^2)**. Linkage disequilibrium with the lead variant, when available.
* **Posterior probability.** Posterior inclusion probability (PIP) of variant being causal after fine-mapping.
* **log(BF)**. The natural logarithm of the Bayes factor, when available.
* **Predicted consequence**. The most severe consequence across all overlapping canonical transcripts, as predicted by [fastVEP](variant.md#transcript-consequences).

The credible set variants table on the credible set page shows the reported beta and standard error.

### Rescaled effect size

Sources report effects on their own scales, or not at all, so reported betas can't be compared across studies. The rescaled effect size is derived from statistics that every source provides instead:

* The absolute Z-score is derived from the p-value.
* The standard error of a per-allele effect is derived from the effect allele frequency, the sample size and the study design. For a quantitative trait it is `sqrt(1 / (2 × EAF × (1 - EAF) × N))`; for a case-control study, the case prevalence (`nCases / nSamples`) is included: `sqrt(1 / (2 × EAF × (1 - EAF) × N × prevalence × (1 - prevalence)))`.
* The rescaled absolute beta is the absolute Z-score multiplied by this standard error.
* The direction is the sign of the conditional beta, otherwise of the reported beta. A quality control flag records which one was used.

The rescaled effect is missing when the p-value, a non-zero beta, the effect allele frequency, the sample size or a supported study design is not available.

## Locus-to-Gene (L2G)

Machine Learning prioritisation of likely causal genes based on available features. L2G integrates multiple features to predict what's the most likely causal gene in the neighbourhood of the observed association. All predictions for protein-coding genes with a score above 0.05 are displayed. See [Locus-to-Gene](gentropy/locus-to-gene-l2g.md) section for a description of the methodology.

### Explaining L2G predictions

Using the [SHAP](https://shap.readthedocs.io/en/latest/example_notebooks/overviews/An%20introduction%20to%20explainable%20AI%20with%20Shapley%20values.html) (SHapley Additive exPlanations) library, we have extracted feature importance values for all L2G predictions. Shapley values provide a principled approach based on game theory to explain the contribution of individual features or groups of features, revealing how each group influences the final L2G score. These contributions are approximated to be additive, meaning the sum of the Shapley values for all feature groups equals the total L2G score or reasonably close to it.

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

<sub>L2G prioritisation for a</sub> [<sub>credible set linking to psoriasis</sub>](https://platform.opentargets.org/credible-set/b8a67437f19eb1607f9219ea17adebe7)

We have aggregated the Shapley values into the main feature groups to understand their relative importance.

> The **base value** represents the baseline before any feature-specific information is considered, and is therefore equivalent for all genes and credible sets.

This approach helps to identify which types of evidence (e.g. distance, colocalisation or functional impact) are most influential for a given locus-gene association. In addition, we can visualise the individual contribution of each feature within the group. As the features within the group are highly correlated, the individual values are less interpretable than the group contribution.

{% hint style="warning" %}
**Additivity of SHAP values**

Because the SHAP analysis is an approximation, in some occasions, the sum of all shapley values might not result in the L2G score.
{% endhint %}

A full description of all features is available here.

**Source**: [Open Targets](gentropy/locus-to-gene-l2g.md)

## Genomic region

The [genome browser](web-interface/genome-browser.md) widget shows the credible set variants, with their posterior probabilities, together with the genes in the region and their L2G scores.

## Enhancer-to-gene predictions

Enhancer-to-gene widget shows the genes relevant to the credible set as determined by overlap with epigenetically derived datasources.  This widget is equivalent to the [enhancer-to-gene widget](gentropy/enhancer-to-gene-encode-re2g.md) found on the variant page of the lead variant in the credible set.&#x20;

## Colocalisation

Credible sets are compared against other credible sets to find overlapping signals. Two overlapping credible sets are those that share at least one variant in the set. The Platform contains all the overlaps between all GWAS vs all GWAS and all GWAS vs all molQTL studies.

For the overlapping pairs of credible sets, estimates for two colocalisation methods are computed:

* [COLOC-PIP](gentropy/colocalisation.md#coloc-colocalisation)
* [eCAVIAR](gentropy/colocalisation.md#ecaviar-colocalisation)&#x20;

Source: [Open Targets](gentropy/colocalisation.md)

### Colocalisation directionality&#x20;

A directionality assessment is included in the colocalisation analysis to help the user interpret the relationship between the two overlapping credible sets.

For every overlapping variant in a pair of overlapping credible sets, the sign of the ratio between both [beta](credible-set.md#credible-set-variants) estimates (the conditional beta when available, otherwise the reported beta) is calculated (+1 or -1), indicating the individual variant directionality. The average of these signs across all overlapping variants in both credible sets is used to estimate the sign estimates. When the average approximates to +1, the two credible sets are assessed to share the **same** directionality. If the average approximates to -1, the two credible sets are interpreted to have **opposite** directionality. In any other case, or when no beta is available, the assessment is declared inconclusive (N/A).

Source: [Open Targets](gentropy/colocalisation.md)

