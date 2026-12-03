---
description: >-
  Overview of the technical infrastructure that supports the Open Targets
  Platform
---

# Platform infrastructure

## Introduction

The Open Targets Platform infrastructure stack is composed of three layers, data, backend and frontend.

1. Data layer
   1. ClickHouse — Contains the bulk of the data served by the API, loaded from the release datasets
   2. OpenSearch — Contains the search indices
2. Backend layer
   1. API — The main backend application, providing the GraphQL engine. Written in Rust, it pages, sorts and searches tables on the server
   2. AI API — The summarising engine for the literature section
3. Frontend layer
   1. Web — A React SPA web application

Currently this infrastructure is hosted on Google Cloud.

The Platform is deployed on Google Kubernetes Engine with Helm charts and Argo CD, using blue/green deployments, from the [platform-deployment-nextgen](https://github.com/opentargets/platform-deployment-nextgen) repository.

## GitHub repositories

### Backend

* [platform-api-nextgen](https://github.com/opentargets/platform-api-nextgen) — GraphQL API
* [platform-ai-api](https://github.com/opentargets/platform-ai-api) — AI API
* [platform-mcp](https://github.com/opentargets/platform-mcp) — MCP

### Frontend

* [platform-webapp](https://github.com/opentargets/platform-webapp) — Open Targets web applications

## Open source contributions

As a consortium committed to developing open-source, freely available tools that support systematic drug target identification and prioritisation, we actively encourage and accept open source contributions to our various repositories.

Please review [our contribution guidelines](https://github.com/opentargets/platform/blob/master/Contribution%20Guidelines.md) and check out the [Open Targets Community](https://community.opentargets.org) to get started.

If you have further questions, please get in touch with us on the [Open Targets Community](https://community.opentargets.org/).
