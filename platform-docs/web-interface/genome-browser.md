---
description: Explore the genomic context of a target, variant or credible set
---

# Genome browser

The genome browser shows the genomic context around a target, a variant or a credible set. It is available as the **Genomic Region** widget on the [target](../target/), [variant](../variant.md) and [credible set](../credible-set.md) profile pages.

The widget draws the genes in the region, grouped by biotype, with their canonical transcripts and exons. All positions are on the GRCh38 build.

* **Target page.** The region is centred on the target's canonical transcript, with the neighbouring genes on both sides.
* **Variant page.** The region spans 180 kb around the variant, with its position marked by a vertical line.
* **Credible set page.** The region covers the credible set variants and the genes with [Locus-to-Gene](../gentropy/locus-to-gene-l2g.md) predictions. A variant track shows the posterior probability of every variant in the credible set, with the lead variant labelled, and genes with an L2G score above 0.05 are highlighted and show their score.

The browser has an overview track of the whole region and a zoomable detail view. You can pan and zoom, hover over a gene or variant to see its details, and click it to keep its tooltip open, with a link to its profile page.

<figure><img src="../.gitbook/assets/genome-browser-credible-set-IL13-eczema.png" alt="Genome browser on a dermatitis and eczema credible set at the IL13 locus"><figcaption><p>Genome browser on a dermatitis and eczema credible set at the IL13 locus</p></figcaption></figure>
