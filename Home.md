Origins is a toolkit for managing domain knowledge.

### What *exactly* is domain knowledge?

Domain knowledge is the opposite of common knowledge. This is generally referred to as having *expertise* in something, such as an trade, area of study, or simply an idea. Having expertise from a knowledge perspective is understanding the domain's vocabularies and their semantics, the assumptions and constraints of the domain (i.e. common sense of a domain), and how this knowledge relates to other domains.

For example, if asked "what is the common cold", majority of people would give a similar and correct answer. If asked what "what is nasopharyngitis" is, most would not know the word and thus could not answer. The latter term is part of a vocabulary that most people outside of healthcare are not aware of and thus do not have the domain knowledge to answer the question.

Domain knowledge is not always black and white. If the question above included the statement, "people catch 'nasopharyngitis' frequently throughout the year", many people would be able to infer "nasopharyngitis" is the "common cold". There is an inverse relationship between available context and required domain knowledge. As more context becomes available, less domain knowledge may be required to communicate information. However there is certainly a drop-off when no amount of context will replace having domain knowledge required for understanding.

The challenge of domain knowledge is maintaining it since it requires effort. This involves updating understanding as new concepts are introduced and as previous concepts are proven invalid or become less important. Likewise, how this change impacts the relationships with other domains.

Origins has it's roots in a healthcare environment for managing semantic links between disparate data models and modeling data-flow processes such as ETL pipelines. Origins provides a simple way of modeling the components and relationships involved in these systems, but more importantly, support for tracking of changes over time, and handling reconciliation between dependent components.

### How is domain knowledge managed?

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