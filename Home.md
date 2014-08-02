Origins is a toolkit for managing domain knowledge.

### What *exactly* is domain knowledge?

Domain knowledge is the opposite of common knowledge. This is generally referred to as having *expertise* in something, such as an trade, area of study, or simply an idea. Having expertise from a knowledge perspective is understanding the domain's vocabularies and their semantics, the assumptions and constraints of the domain (i.e. common sense of a domain), and how this knowledge relates to other domains.

For example, if asked *"what is the common cold"*, the majority of people would be able to answer correctly. If asked what *"what is nasopharyngitis"* is, most would not know the word and thus could not answer. The latter term is part of a vocabulary that most people outside of healthcare are not aware of and thus do not have the domain knowledge to answer the question.

Domain knowledge is not always black and white. If the question above included the statement, *"people catch 'nasopharyngitis' frequently throughout the year"*, many people would be able to infer "nasopharyngitis" is the "common cold". There is an inverse relationship between available context and required domain knowledge. As more context becomes available, less domain knowledge may be required to communicate information. However there is certainly a drop-off where no amount of context will replace having the necessary domain knowledge for understanding.

The challenge of domain knowledge is maintaining it over time since it requires deliberate effort and exposure to the domain. This involves refining current knowledge, learning new concepts, and pruning concepts that no longer valid or important. Furthermore, these changes inevitably impact how the domain is related to others.

### How is domain knowledge managed?

Origins has it's roots in a healthcare environment for managing semantic links between disparate data models and modeling data-flow processes such as ETL pipelines. Origins provides a simple way of modeling the components and relationships involved in these systems, but more importantly, support for tracking of changes over time, and handling reconciliation between dependent components.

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