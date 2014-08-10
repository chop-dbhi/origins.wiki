### Overview

Origins is a free and open source toolkit for building information [dependency graphs](http://en.wikipedia.org/wiki/Dependency_graph) across your data, systems, and operations.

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

*Thanks to Patrick Henning for providing input to previous drafts.*