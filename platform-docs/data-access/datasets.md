# Download datasets

To support more complex and systematic queries, we provide all datasets as data downloads.

A list of all datasets is available in the [Platform Data Downloads](https://platform.opentargets.org/downloads) page.

## Downloads page

The downloads page shows every dataset in the release, with its description, its **Schema** and the ways to **Access data**. You can search the datasets by name, identifier or description, and filter them by category. Two views are available from the **Cards | Network** switch:

* **Cards** lists the datasets as cards.
* **Network** shows how the datasets connect. Each dataset is a node, and datasets are stacked in one column per category (e.g. Target, Disease, Drug, Genetics). A line links two datasets when one references the other, for example through a shared target, disease or drug identifier. The most connected categories sit in the centre. Select a dataset to highlight its direct connections and open a panel listing them, which you can filter and expand by category.

<figure><img src="../.gitbook/assets/downloads-network-overview.png" alt="Network view of the downloads page"><figcaption><p>Network view of the downloads page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/downloads-network-credible-set.png" alt="A selected dataset with its connected datasets" width="375"><figcaption><p>A selected dataset with its connected datasets</p></figcaption></figure>

### Building a data bundle

To download several datasets at once, add them to your bag:

1. Use **Add to bag** on a dataset card, or on a dataset in the network view. From the network view, you can also add all the connections of a dataset in a category with **+ Add all**, and **+ Add all to bag** adds every dataset that matches your search and filters.
2. Open the bag (**Your data bundle**) from the toolbar. It lists the file location of each dataset, and you can remove datasets or empty the bag.
3. Copy the access script for all the datasets in the bag, for the Google Cloud CLI, AWS CLI, rsync or wget.

In the network view, the **Bag** option shows only the datasets in your bag and the connections between them. The bag is kept in your browser, so it is still there when you come back to the page.

All Platform **datasets** are available as a distributed collection of data. This implies that for each dataset, there will be a directory with a list of partitioned files. Currently, we produce our datasets in Parquet. This formats allow us to expose nested information in a machine-readable way.&#x20;

Archive datasets, as well as input files and other secondary products, are also made available in the [FTP server](http://ftp.ebi.ac.uk/pub/databases/opentargets/platform/) and [Google Cloud Platform](https://console.cloud.google.com/storage/browser/open-targets-data-releases).

Below, we describe how to download, access and query this information in a step-by-step guide.

## Download

Below is a walkthrough on how to download the `disease` dataset from the `26.12` release in Parquet format using different approaches.

We recommend using **lftp** with a command line client, and when using tools like _wget_, _curl_, etc., use _https://_ rather than _ftp://_

#### Using rsync

`rsync` is a command line tool for efficiently transferring and synchronising files between a computer and an external hard drive.

```bash
rsync -rpltvz --delete rsync.ebi.ac.uk::pub/databases/opentargets/platform/26.12/output/disease .
```

#### Using wget

`wget` is a command line tool that retrieves content from web servers and widely available in Unix systems.

```bash
wget --recursive --no-parent --no-host-directories --cut-dirs 8 \
https://ftp.ebi.ac.uk/pub/databases/opentargets/platform/26.12/output/disease
```

#### Using Google Cloud Platform (paywalled after 1TB)

Users with Google Cloud Platform account can download the datasets through the Google Cloud Console or using `gsutil` command-line tool.

```bash
gsutil -m cp -r gs://open-targets-data-releases/26.12/output/disease
```

#### Other ways to access data

If you are using a non-Linux or non-Unix machine (e.g. Windows), you can access our FTP service using an FTP client like FileZilla or the Windows `ftp` command. For more information, including tips and workarounds, see the [Community Windows `ftp` thread](https://community.opentargets.org/t/how-to-query-api-by-drug-trade-name/316/3?u=ahercules).

## Accessing and querying datasets

To read the information available in the partitioned datasets, there is no need to manipulate or concatenate files. Datasets can be read directly using the dataset path.

The next scripts provide a proof-of-concept example using the ClinVar evidence provided by the European Variation Archive. The next scripts show how to:

* Read a dataset
* Explore the schema of the dataset
* Select a subset of information (columns)
* Display the information

First of all the dataset needs to be downloaded as described in the previous section. For simplicity, only EVA evidence is downloaded, but all evidence can be downloaded at once using the same approach.

```bash
gsutil -m cp -r gs://open-targets-data-releases/26.12/output/evidence_eva
```

The next scripts make use of Apache Spark ([PySpark](https://spark.apache.org/docs/latest/api/python/index.html) or [Sparklyr](https://spark.rstudio.com)) to read and query the dataset using modern functional programming approaches. These packages need to be installed in their respective environments.

The next query only displays 6 fields of the ClinVar evidence but there are other non-null values available. The **schema** is the best way to explore what's available and query the most relevant information. All Platform evidence share the same schema, so there will be a long list of fields that might not be informative for ClinVar but will be relevant if trying to query other data sources.

Dealing with nested information can sometimes be tedious. The Platform aims to minimise the nestiness of the data, however some level of structure is sometimes required. Spark provides a series of functions to deal with complex nested information. The scripts provide an example on how the `clinicalSignificances` array is flattened using the `explode` function.

Once loaded into Python or R, the user can decide to continue using Spark, write the output to a file or use alternative libraries to process the information (e.g. `pandas`, `tidyverse`, etc.).

{% tabs %}
{% tab title="Python" %}
```python
from pyspark import SparkConf
from pyspark.sql import SparkSession
import pyspark.sql.functions as F

# path to ClinVar (EVA) evidence dataset 
# directory stored on your local machine
evidencePath = "local directory path - e.g. /User/downloads/evidence_eva"

# establish spark connection
spark = (
    SparkSession.builder
    .master('local[*]')
    .getOrCreate()
)

# read evidence dataset
evd = spark.read.parquet(evidencePath)

# Browse the evidence schema
evd.printSchema()

# select fields of interest
evdSelect = (evd
 .select("targetId",
         "diseaseId",
         "variantRsId",
         "studyId",
         F.explode("clinicalSignificances").alias("cs"),
         "confidence")
 )
 evdSelect.show()

# +---------------+--------------+-----------+------------+--------------------+--------------------+
# |       targetId|     diseaseId|variantRsId|     studyId|                  cs|          confidence|
# +---------------+--------------+-----------+------------+--------------------+--------------------+
# |ENSG00000153201|Orphanet_88619|rs773278648|RCV001042548|uncertain signifi...|criteria provided...|
# |ENSG00000115718|  Orphanet_745|       null|RCV001134697|uncertain signifi...|criteria provided...|
# |ENSG00000107147|    HP_0001250|rs539139475|RCV000720408|       likely benign|criteria provided...|
# |ENSG00000175426|Orphanet_71528|rs142567487|RCV000292648|uncertain signifi...|criteria provided...|
# |ENSG00000169174|   EFO_0004911|rs563024336|RCV000375546|uncertain signifi...|criteria provided...|
# |ENSG00000140521|  Orphanet_298|rs376306906|RCV000763992|uncertain signifi...|criteria provided...|
# |ENSG00000134982|   EFO_0005842| rs74627407|RCV000073743|               other|no assertion crit...|
# |ENSG00000187498| MONDO_0008289|rs146288748|RCV001111533|uncertain signifi...|criteria provided...|
# |ENSG00000116688|Orphanet_64749|rs119103265|RCV000857104|uncertain signifi...|no assertion crit...|
# |ENSG00000133812|Orphanet_99956|rs562275980|RCV000367609|uncertain signifi...|criteria provided...|
# +---------------+--------------+-----------+------------+--------------------+--------------------+
# only showing top 10 rows

# Convert to a Pandas Dataframe
evdSelect.toPandas()
```
{% endtab %}

{% tab title="R" %}
```r
library(dplyr)
library(sparklyr)
library(sparklyr.nested)

## path to ClinVar (EVA) evidence dataset 
## directory stored on your local machine
evidencePath <- "local directory path - e.g. /User/downloads/evidence_eva"

## establish connection
sc <- spark_connect(master = "local")

## read evidence dataset
evd <- spark_read_parquet(sc,
                          path = evidencePath)
## Browse the evidence schema
columns <- evd %>%
  sdf_schema() %>%
  lapply(function(x) do.call(tibble, x)) %>%
  bind_rows()

## select fields of interest
evdSelect <- evd %>%
  select(targetId,
         diseaseId,
         variantRsId,
         studyId,
         clinicalSignificances,
         confidence) %>%
  sdf_explode(clinicalSignificances)

##  # Source: spark<?> [?? x 6]
##    targetId   diseaseId   variantRsId studyId  clinicalSignific… confidence     
##    <chr>      <chr>       <chr>       <chr>    <chr>             <chr>          
##  1 ENSG00000… Orphanet_8… rs773278648 RCV0010… uncertain signif… criteria provi…
##  2 ENSG00000… Orphanet_7… NA          RCV0011… uncertain signif… criteria provi…
##  3 ENSG00000… HP_0001250  rs539139475 RCV0007… likely benign     criteria provi…
##  4 ENSG00000… Orphanet_7… rs142567487 RCV0002… uncertain signif… criteria provi…
##  5 ENSG00000… EFO_0004911 rs563024336 RCV0003… uncertain signif… criteria provi…
##  6 ENSG00000… Orphanet_2… rs376306906 RCV0007… uncertain signif… criteria provi…
##  7 ENSG00000… EFO_0005842 rs74627407  RCV0000… other             no assertion c…
##  8 ENSG00000… MONDO_0008… rs146288748 RCV0011… uncertain signif… criteria provi…
##  9 ENSG00000… Orphanet_6… rs119103265 RCV0008… uncertain signif… no assertion c…
## 10 ENSG00000… Orphanet_9… rs562275980 RCV0003… uncertain signif… criteria provi…
## # … with more rows

# Convert to a dplyr tibble
evdSelect %>%
  collect()
```
{% endtab %}
{% endtabs %}

## File formats&#x20;

The Open Targets data generation pipeline produces outputs only in **Parquet** file format. The pipeline no longer produces outputs in JSON file format. This is due to Parquet file format having favourable features like:&#x20;

* built-in schema and data typing
* size-efficiency when compressed
* efficient reading
* the wide availability of interfaces with most dataframe libraries

If you are new to Parquet and switching over from JSON, the change should be simple and your pipeline should be faster at reading the data. There are various examples of Parquet file readers from popular data frame libraries in [R](https://www.rdocumentation.org/packages/arrow/versions/0.14.1/topics/read_parquet), [Spark](https://spark.apache.org/docs/3.5.1/sql-data-sources-parquet.html), [Polar](https://docs.pola.rs/user-guide/io/parquet/), [Pandas](https://pandas.pydata.org/docs/reference/api/pandas.read_parquet.html). Typically the reader is built on the Apache Arrow [library](https://arrow.apache.org/), which itself has APIs in many languages should you need them.

If you don’t wish to read data into dataframes and instead want to read the data as JSON (newline delimited), Open Targets has its [in-house tool `p2j` (python)](https://github.com/opentargets/p2j) for converting parquet to newline delimited JSON.

{% hint style="info" %}
Post 25.03, the data downloads paths have changed as now only parquet file format is available. Also there are minor changes to the name of the dataset (snake\_case & singular). More details can be found [here](https://community.opentargets.org/t/issues-with-gcp-big-query/1704/5).

* Previous releases (till 24.09):
  * `https://ftp.ebi.ac.uk/pub/databases/opentargets/platform/24.09/output/etl/parquet/associationByOverallDirect/`
* 25.03 release (and therafter):&#x20;
  * `https://ftp.ebi.ac.uk/pub/databases/opentargets/platform/25.03/output/association_by_datasource_direct/`
{% endhint %}

## Tutorials and how-to guides

For more information on how to access and work with [our data downloads](https://platform.opentargets.org/downloads/data) and example scripts based on actual use cases and research questions, check out the [Open Targets Community](http://community.opentargets.org).
