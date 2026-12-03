# Gentropy

Gentropy is an open-source Python package to facilitate the interpretation and analysis of GWAS and functional genomic studies for target identification. The Platform leverages Gentropy to perform post-GWAS analysis and derive the evidence and datasets for web portal visualisation.

Gentropy provides a set of data models, data ingestion methods and statistical analysis organised in discrete steps to maximise re-usability. Credible sets follow the Gentropy data model, with one dataset for the credible sets and another for their variants (see [credible set data](../credible-set.md#credible-set-data)). Study and credible set validation, the variant index and the Locus-to-Gene model run in the Platform data pipeline, on the same data models. Gentropy is designed with scalability in mind, so it's suitable for small dedicated analysis but also for the high-performing orchestrated tasks required to generate the data-lake that populates the Open Targets Platform.

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
See more in the Gentropy 📖 [documentation](https://opentargets.github.io/gentropy/).
{% endhint %}
