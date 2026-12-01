# GraphQL API

The Open Targets Platform GraphQL API — available at [https://api.platform.opentargets.org/api/v4/graphql](https://api.platform.opentargets.org/api/v4/graphql) — gives language-agnostic access to our data, along with other key benefits:

1. You can construct a query that returns only the fields that you need
2. You can build graphical queries that traverse a data graph through resolvable entities and this reduces the need for multiple queries
3. You can open the [GraphQL API playground](https://api.platform.opentargets.org/api/v4/graphql) in your browser, with built-in documentation and schema showing required and optional parameters
4. You can view the [schema](https://api.platform.opentargets.org/api/v4/graphql/schema) that shows the available fields for each object along with a description and data type attribute
5. You only have to use `POST` requests with a simple query string and variables object

The API is written in Rust ([platform-api-nextgen](https://github.com/opentargets/platform-api-nextgen)) and serves the data from ClickHouse, with OpenSearch for search. Lists and tables are paged, sorted and searched on the server, so you can retrieve large result sets, such as Europe PMC evidence or the variants of a credible set, one page at a time.

Our GraphQL API is designed for queries about a single target, disease/phenotype, drug, variant, study, credible set or target-disease association, or a short list of them. For more systematic queries (e.g. for all targets), please use [our data downloads](datasets.md) or [our Google BigQuery instance](google-bigquery.md).

## Available queries

The endpoint for our GraphQL API is:

```
https://api.platform.opentargets.org/api/v4/graphql
```

All queries are sent to this endpoint. The main entry points of the schema are:

**target / targets:** annotation information for targets including tractability assessments, mouse phenotype models, and baseline expression; also contains data on diseases and phenotypes associated with the given target

**disease / diseases:** annotation information for diseases and phenotypes including ontology, drugs and clinical candidates, and clinical signs and symptoms; also contains data on targets associated with the given disease or phenotype

**drug / drugs:** annotation information for compounds and drugs including mechanisms of action, indications, and pharmacovigilance data

**variant / variants:** annotation information for variants including population allele frequencies, variant effect, transcript consequences, and credible sets associated with complex traits containing the variant

**study / studies:** annotation information for studies including trait or phenotype, publication, cohort information and list of credible sets associated with the study

**credibleSet / credibleSets:** annotation information for credible sets including the complete sets of variants in the credible set, gene assignment based on our L2G predictions and colocalisation metrics

**search, mapIds and facets:** search and exact identifier mapping across all entities contained within the Platform

The plural queries (e.g. `targets(ensemblIds: [...])`) take a list of identifiers and return a page of results.

## Pagination, sorting and search

Lists in the API are paged with an offset. Fields that return a list take a `page` argument with a zero-based page `index` and a page `size` (10 by default, up to 100,000), and return the total `count` together with the `rows` of the requested page:

```graphql
associatedTargets(page: { index: 0, size: 50 }) {
  count
  rows {
    target { id approvedSymbol }
    score
  }
}
```

To retrieve the next page, increase `index`. Table views, such as the credible set and evidence tables, also take `sort` and `search` arguments, so you can order and filter the rows on the server. The [schema](https://api.platform.opentargets.org/api/v4/graphql/schema) and the playground documentation list the arguments of each field.

{% hint style="info" %}
The API rejects queries that are too deep or too complex. If you need the same information for many entities, split the query or use the [data downloads](datasets.md).
{% endhint %}

## Example GraphQL query

Below is an example GraphQL query for AR (ENSG00000169083) that will return Genetic Constraint and Tractability data.

```graphql
query targetInfo {
  target(ensemblId: "ENSG00000169083") {
    id
    approvedSymbol
    biotype
    geneticConstraint {
      constraintType
      exp
      obs
      score
      oe
      oeLower
      oeUpper
    }
    tractability {
      label
      modality
      value
    }
  }
}
```

To run this query, paste it into the [GraphQL API playground](https://api.platform.opentargets.org/api/v4/graphql). More example queries are available on the [Platform API page](https://platform.opentargets.org/api).

The next example returns the first 10 targets associated with multiple sclerosis (MONDO\_0005301), with the overall association score and the score from each data source:

```graphql
query diseaseAssociations($efoId: String!, $page: Page!) {
  disease(efoId: $efoId) {
    id
    name
    associatedTargets(page: $page) {
      count
      rows {
        target {
          id
          approvedSymbol
        }
        score
        datasourceScores {
          id
          score
        }
      }
    }
  }
}
```

with the variables:

```json
{
  "efoId": "MONDO_0005301",
  "page": { "index": 0, "size": 10 }
}
```

Using GraphQL's [query strings](https://graphql.org/learn/queries/) and [variables object](https://graphql.org/graphql-js/passing-arguments/) constructs, you can also access the data using a programming language that supports HTTP `POST` requests. While this is a valid approach, we discourage users from repeatedly querying the GraphQL API one entity at a time. Instead, our comprehensive [datasets available for download ](datasets.md)provide a simpler and more performant strategy to achieve the same result.

### Sample scripts

Below is an example script using the same AR query above, but written for Python and R:

{% tabs %}
{% tab title="Python" %}
```python
#!/usr/bin/env python3

# Import relevant libraries to make HTTP requests and parse JSON response
import requests
import json

# Set gene_id variable for AR (androgen receptor)
gene_id = "ENSG00000169083"

# Build query string to get general information about AR and genetic constraint and tractability assessments 
query_string = """
  query target($ensemblId: String!){
    target(ensemblId: $ensemblId){
      id
      approvedSymbol
      biotype
      geneticConstraint {
        constraintType
        exp
        obs
        score
        oe
        oeLower
        oeUpper
      }
      tractability {
        label
        modality
        value
      }
    }
  }
"""

# Set variables object of arguments to be passed to endpoint
variables = {"ensemblId": gene_id}

# Set base URL of GraphQL API endpoint
base_url = "https://api.platform.opentargets.org/api/v4/graphql"

# Perform POST request and check status code of response
r = requests.post(base_url, json={"query": query_string, "variables": variables})
print(r.status_code)

# Transform API response from JSON into Python dictionary and print in console
api_response = json.loads(r.text)
print(api_response)
```
{% endtab %}

{% tab title="R" %}
```r
# Install relevant library for HTTP requests
library(httr)

# Set gene_id variable for AR (androgen receptor)
gene_id <- "ENSG00000169083"

# Build query string to get general information about AR and genetic constraint and tractability assessments 
query_string = "
  query target($ensemblId: String!){
    target(ensemblId: $ensemblId){
      id
      approvedSymbol
      biotype
      geneticConstraint {
        constraintType
        exp
        obs
        score
        oe
        oeLower
        oeUpper
      }
      tractability {
        label
        modality
        value
      }
    }
  }
"

# Set base URL of GraphQL API endpoint
base_url <- "https://api.platform.opentargets.org/api/v4/graphql"

# Set variables object of arguments to be passed to endpoint
variables <- list("ensemblId" = gene_id)

# Construct POST request body object with query string and variables
post_body <- list(query = query_string, variables = variables)

# Perform POST request
r <- POST(url=base_url, body=post_body, encode='json')

# Print data to RStudio console
print(content(r)$data)
```
{% endtab %}
{% endtabs %}

## Tutorials and how-to guides

{% embed url="https://youtu.be/_sZR0VxpwqE" %}

For more information on how to use the GraphQL API and example queries based on actual use cases and research questions, check out the [Open Targets Community](https://community.opentargets.org).
