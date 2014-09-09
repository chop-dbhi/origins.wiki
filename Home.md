- [Overview](#overview)
- [Target Applications](#target-applications)

### Overview

Origins is a free and open source service for building information [dependency graphs](http://en.wikipedia.org/wiki/Dependency_graph) across your data, systems, and operations.

Origins is easy to start using and immediately adds value to your team or organization. Its primary feature, however, is handling the inevitable change that occurs over time to your data, systems, and operations using integrated [data provenance](http://en.wikipedia.org/wiki/Provenance#Data_provenance) models and techniques.

---

Origins has been developed as a result of many years of building data integration and analysis applications for healthcare data. The observed and constant challenges of these systems include:

- modeling the systems and processes involved in the application and how they are related to each other
- making this "modeled" information transparent and accessible to non-technical people
- handling changes to the underlying systems, processes, or integration requirements over time

Origins was built to deal with these challenges and focuses on *modeling*, *organizing*, and *tracking* the [[domain knowledge|FAQ#what-exactly-is-domain-knowledge]] involved in building these kinds of applications.

Modeling domain knowledge involves identifying:

- the components involved with application
- the relationships between components as defined or apply to the application
- which relationships represents a dependence between components

Organizing domain knowledge involves:

- combining components and relationships into resources for modularity and composability
- grouping resources into one or more collections for classification and discoverability

Tracking domain knowledge involves:

- maintaining a change history for each component or relationship
- assessing the dependency chain of changed components
- accounting for whom or what influences change to components and relationships

---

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