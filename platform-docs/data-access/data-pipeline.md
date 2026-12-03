---
description: >-
  The Open Targets data pipeline is a complex process orchestrated in Apache
  Airflow, and it is divided into data acquisition, transformation and data
  output.
---

# Data pipeline

## Introduction

The data pipeline is composed of multiple elements:

1. Data and evidence generation processes
2. Input stage
3. Transformation stage and ETL processes
4. Output stage
5. Gentropy-specific processes
6. Orchestration

## GitHub repositories

### Data and evidence

* [curation](https://github.com/opentargets/curation) — Open Targets curation repository
* [json\_schema](https://github.com/opentargets/json_schema) — evidence object schema used for evidence and association scoring
* [OnToma](https://github.com/opentargets/OnToma) — Python package for mapping ontology terms to the disease, target, and drug indices

### Gentropy

* [gentropy](https://github.com/opentargets/gentropy) — Open Targets' genomics toolkit

See [here](https://app.gitbook.com/o/-LC3OlEMulAutIN2QOro/s/-MU4dMxOmLaVNWfVNvpC/~/changes/506/gentropy) for more info on the Gentropy pipelines.&#x20;

### Unified pipeline

* [pipeline](https://github.com/opentargets/pipeline) — the Open Targets data pipeline, which generates each Platform data release. It holds:
  * **pis** — **P**ipeline **I**nput **S**tage: fetches, validates and arranges the input data, using the [otter](https://github.com/opentargets/otter) (**O**pen **T**argets' **T**ask **E**xecuto**R**) library
  * **pts** — **P**ipeline **T**ransformation **S**tage: transforms the input data into the output datasets
  * **orchestration** — the Airflow DAGs that run the full pipeline
* [platform-output-support](https://github.com/opentargets/platform-output-support): scripts for infrastructure tasks and generating a Platform release

The orchestration occurs on Airflow using Google Cloud as the cloud resource provider. The logic of the orchestration is based on the steps. The combination of steps forms directed acyclic graphs (DAGs).&#x20;

The unified pipeline uses many [static assets](https://app.gitbook.com/o/-LC3OlEMulAutIN2QOro/s/-MU4dMxOmLaVNWfVNvpC/~/changes/506/gentropy#static-assets) (link), like Open Targets related data and data needed to run Genetics ETL.

If you have further questions, please get in touch with us on the [Open Targets Community](https://community.opentargets.org/).
