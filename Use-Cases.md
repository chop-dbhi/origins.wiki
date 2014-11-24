### Project management

Projects begin with a set of decisions (requirements or ideas) that act as the basis for all decisions going forward. A decision may explicitly define a set of outcomes that are expected once the implementation is carried out. However, most decisions hold a set of assumptions that imply the expected outcomes.

For example, a requirement may be for "the website to have a green color scheme". A designer will create the color scheme and apply it to the website. After review, the powers that be may decide to change the requirement to a "blue color scheme". As a result, the design will need to change.

The above example can be generalized to a decision tree and the implementations of those decisions. When a decision changes a new path must be formed in the decision tree with the new information. Any paths downstream from that decision must be re-evaluated to whether the decisions and implementations are still valid.

Origins supports building decision trees by creating links between "things". In this example, a "thing" is a decision, idea, requirement, or implementation. Once the links are created, changes to a "thing" will result in a notification of the dependent things that are affected. For minor cases the link can be "re-established", but in other cases the dependent things may need to change as well.

### Data integration

Applications or services that involve data from multiple heterogeneous sources must define how those data are related. In the simplest case a mapping can be defined between the relevant fields, such as "field A in source X is the same as field A in source Y". In more complicated (and realistic) mappings, a transformation is typically needed on one of the sides to make it structurally compatible or semantically equivalent to the other data.

These mappings are typically encoded in implementation of the integration pipeline in extract, transform, and load (ETL) scripts or point-and-click data integration software. This reduces the visibility of how data is actually linked to non-technical stakeholders.

Origins can be used to declare the mappings between data sources independent of the implementation. This increases the visibility of how data is being linked and more importantly makes it possible to track changes to those data and links over time as the data sources evolve.

Another benefit of creating the links between fields in Origins is that it can be incrementally during the planning phases. Rather than jumping to the implementation while the requirements are still evolving, the modeling can be done in Origins.