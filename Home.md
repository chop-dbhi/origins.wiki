- [Overview](#overview)
- [Target Applications](#target-applications)

### Overview

Origins is a free and open source service for building information [dependency graphs](http://en.wikipedia.org/wiki/Dependency_graph) across your data, systems, and operations.

Origins is easy to start using and immediately adds value to your team or organization. Its primary feature, however, is handling the inevitable change that occurs over time to your data, systems, and operations using integrated [data provenance](http://en.wikipedia.org/wiki/Provenance#Data_provenance) models and techniques.

*Learn more about the project on the [[About]] page.*

### Features

- Simple data model for modeling *resources* and their individual *components*
- Create typed *relationships* between components with support for declaring dependence between them
- Transparent versioning of data using provenance techniques
- HTTP REST API as the primary interface for usage
- Ability to register [webhooks](http://en.wikipedia.org/wiki/Webhook) for each data type or individual components

### Target Applications

Below are a list of applications that are being used in practice or are being targeted by Origins' design.

#### Data integration

Data integration is generally either preliminary work to incorporate data to perform some specific analysis or it's a large-scale data warehousing project. In either case the decisions made and general process are similar.

The resources involved typically include:

- Inclusion and exclusion criteria of data
    - e.g. "include people who live in new york", "prune items from the feed older than 5 minutes"
- The chosen sources data whether it be existing systems or prospective capture
    - e.g. census_data.csv, https://example.org/feed.json
    - The structure of these resources would represented as discrete components, e.g. column "name" vs. "age"
- The target data model/structure the data will be loaded into
    - e.g. "table 'person' in a PostgreSQL database"
- Code/process that performs the extract, transform and load (ETL) from the data sources into the target
    - Consists of queries, requests, mappings, aggregation, etc.
    - This process changes most often due to changes made to the above resources or due to technical constraints. In either case, knowing when, what, and why something changed increases the trustworthiness of the data.

---

**Next:** [[Getting Started]]