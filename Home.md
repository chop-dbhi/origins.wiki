### Origins is a toolkit for managing domain knowledge.

### Background

Origins was created based on a history of developing complex integration processes of healthcare data. The challenges in this process involve:

- modeling how data from each source system are related or processed
- making this "modeled" information accessible to the non-technical people
- handling changes to the data sources or requirements of the integration over time

The target audience of Origins are those working with a wide variety of data or data integration/processing workflows.

### What exactly *is* domain knowledge?

Domain knowledge refers to having skillful awareness or familiarity in a specific area, such as a trade, subject of study, or simply an idea. Having expert knowledge in a domain requires understanding its vocabulary (and the semantics thereof), its assumptions and constraints, and its relation to other domains.

If asked, *"What is the common cold?"*, the majority of people would answer acceptably. If asked, *"What is nasopharyngitis?"*, most would have trouble understanding because they wouldn't know the word "nasopharyngitis" - part of the vocabulary that belongs to healthcare domain knowledge.

Domain knowledge isn't always black and white. If told, *"People catch 'nasopharyngitis' frequently throughout the year."*, many would infer that "nasopharyngitis" refers to "the common cold". There is an inverse relationship between provided context and required domain knowledge, though. As better context is provided, less domain knowledge may be required to communicate effectively. However, there's a drop-off where it seems no amount of provided context can acceptably replace understanding the necessary domain knowledge.

A challenge of having domain knowledge is maintaining it over time. It requires deliberate effort and exposure to the domain - refining current knowledge, learning new concepts, and pruning those that are no longer valid or important. These changes are ongoing and impact the way the domain is understood in relation to others.

### How is domain knowledge managed?

Origins has its roots in a healthcare environment for managing semantic links between disparate data models and modeling data-flow processes such as ETL pipelines. Origins provides a simple way of modeling the components and relationships involved in these systems, but more importantly, support for tracking of changes over time, and handling reconciliation between dependent components.

Modeling domain knowledge involves three steps.

- identifying components relevant to the application
- defining relationships between components understood by the domain
- declaring dependence in relationships for automatic change propagation

Organizing domain knowledge involves:

- combining components and relationships into resources for application context
- grouping resources into one or more collections for organization and discoverability

Tracking domain knowledge involves:

- accounting for whom or what influence the components and relationships
- maintaining a change history for each component or relationship
- assessing dependents of changed components

---

*Thanks to Patrick Henning for providing input to previous drafts.*