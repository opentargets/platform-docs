# Data and code access

To support systematic identification and prioritisation of drug targets, we are committed to making our data open and available in a variety of formats to support academic research purposes and commercial activities. For more information, see our [Licence documentation](../licence/).

**Citation:** If you use our data in your research or commercial product, please [cite our latest publication](../citation.md).

There are a variety of ways to access our data, depending on user needs.

For queries about a **single entity or target-disease association**, we recommend that you use:

* Our intuitive [web interface](../web-interface/) with data tables and data visualisations that can be downloaded/exported in multiple formats, including TSV and JSON. The export functionality on the [Associations on the Fly](../web-interface/associations-on-the-fly.md) and [Target Prioritisation](../web-interface/target-prioritisation.md) pages downloads either the entire dataset view or a customised view, including custom control changes, a subset of data types (aggregations) or data from pinned targets only.
* Our robust [GraphQL API](graphql-api.md) with endpoints that can be accessed with the programming language of your choice and an [interactive playground](https://api.platform.opentargets.org/api/v4/graphql) where you can try out sample queries.

For more **complex, systematic queries**, we recommend that you use:

* Our comprehensive set of [data downloads](datasets.md) available via [FTP](https://ftp.ebi.ac.uk/pub/databases/opentargets/platform/), [Google Cloud](https://console.cloud.google.com/marketplace/product/bigquery-public-data/open-targets-platform?project=open-targets-genetics\&inv=1\&invt=Abwwaw), [Microsoft Azure Open Datasets](https://learn.microsoft.com/en-us/azure/open-datasets/dataset-open-targets) and [AWS Open Registry Dataset](platform-datasets-on-aws.md).
* Our [**Datasets page**](https://platform.opentargets.org/downloads), which shows every dataset available (**Cards**) and how the datasets are connected (**Network**). You can add the datasets you need to your data bag and download them together. See the [Datasets page guide](download-datasets-page-guide.md).
* Our [Google BigQuery](google-bigquery.md) instance that supports SQL-like queries and allows you to export data to your own Google Cloud Storage bucket. This data is available as a [BigQuery Public Dataset](https://cloud.google.com/bigquery/public-data).

For **agentic AI access**, our [Model Context Protocol (MCP)](model-context-protocol.md) server is available. MCP tool usage by different LLMs has been benchmarked against a set of questions and answers across different datasets in the Open Targets Platform ([Carli et al., 2026 preprint](https://www.biorxiv.org/content/10.64898/2026.09.01.748513v1)).
