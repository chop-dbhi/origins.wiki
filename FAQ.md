### What exactly does it mean for an object to be *invalid*?

Invalidation applies to objects that are:

- Previous versions
- Deleted
- Deprecated

Data provenance requires immutability, otherwise the provenance itself would be corrupt. For example, if I have a task with a set of sub-tasks and I (physically) delete the task, the sub-tasks would be *orphaned* since they are no longer have a reference. The alternate is to *invalidate* the task ("deletion" being the cause) so the sub-tasks continue to have context. The task itself may no longer be relevant at a high-level, but the sub-tasks are effectively corrupt unless the task is maintained.

Origins takes this approach with data as well. Nothing is physically deleted when using the public API. Invalid objects will not appear by default in lists of things, but are accessible directly (URL) and in some cases by an additional flag (e.g. `invalid=show`).

### Does Origins handle authorization or multi-tenancy?

Not currently. However, there is an [open discussion](https://github.com/cbmi/origins/issues/85) about whether it is appropriate for Origins to support this layer and to what extent. Please join the discussion and share your thoughts and use cases!

### What exactly *is* domain knowledge?

Domain knowledge refers to having skillful awareness or familiarity in a specific area, such as a trade, subject of study, or simply an idea. Having expert knowledge in a domain requires understanding its vocabulary (and the semantics thereof), its assumptions and constraints, and its relation to other domains.

If asked, *"What is the common cold?"*, the majority of people would answer acceptably. If asked, *"What is nasopharyngitis?"*, most would have trouble understanding because they wouldn't know the word "nasopharyngitis" - part of the vocabulary that belongs to healthcare domain knowledge.

Domain knowledge isn't always black and white. If told, *"People catch 'nasopharyngitis' frequently throughout the year."*, many would infer that "nasopharyngitis" refers to "the common cold". There is an inverse relationship between provided context and required domain knowledge, though. As better context is provided, less domain knowledge may be required to communicate effectively. However, there's a drop-off where it seems no amount of provided context can acceptably replace understanding the necessary domain knowledge.

A challenge of having domain knowledge is maintaining it over time. It requires deliberate effort and exposure to the domain - refining current knowledge, learning new concepts, and pruning those that are no longer valid or important. These changes are ongoing and impact the way the domain is understood in relation to others.

### How does a provenance graph differ from a logging system?

Most logging systems are designed to emit events that are represented as records/tuples, typically written to a [logfile](http://en.wikipedia.org/wiki/Logfile) or database. Logging of this kind is generally intended for high-throughput transactional events where each event is typically isolated. This has a very different purpose from a provenance graph where each event may be connected to multiple distinct objects each of which may be connected to other objects. Furthermore, being in a native graph database, queries can be ran to ask questions or make assertions about the provenance.

These two concepts are not mutually exclusive and possibly complementary. Log records *could* be used to build a provenance graph if the record format is robust enough to prevent ambiguity between objects that are involved.

### How can an object *branch* be modeled in the graph?

The provenance data model defines a derivation relation denoting one entity is derived from another entity in some way. When generating a new entity, the entities it had derived from can be specified which describes it's lineage. When an existing object changes, a new revision is created and the previous is invalidated. A branch is similar except the generated revision is of a separate object.

For example, if object `A` has two revisions `a1` and `a2`, object `B` could be defined with `b1` deriving from `a2`. Although `B` is derived from `A` provenance is stored independently for `A` and `B`.

### What is a *dependent entity* and how is it modeled?

Dependence can be explained with a familiar example. 

Most commenting systems allow comments to be edited in-place. The following (fairly common) scenario describes how editing a comment effectively *corrupts* replies.

- Bob writes comment
- Sue replies to comment
- Bob edits his comment
- Bill reads Bob's comment and then Sue's reply
- Sue's reply does not make sense to Bill

The simple act of Bob updating his original comment effectively *invalidated* replies that were made prior to the edit. The web is grounded on concurrent access of resources. However, resources that have no mechanism for tracking change will result in confused users.

Provenance data is, by definition, immutable and changes to an *existing* entity is impossible. An *update* in provenance speak is a physically equivalent to a new derivation of the entity.

The above scenario can be more explicitly represented using time:

- Bob writes comment(8:20)
- Sue replies(8:27) to comment(8:20)
- Bob edits(8:28) his comment(8:20)
- Bill reads Bob's comment(8:28) and then Sue's reply(8:27)
- Sue's reply(8:27) does not make sense to Bill

It's clear why Sue's reply may not make sense to Bill since he read it after Bob's edit. Bob's edit invalidates his previous comment and implicitly invalidates Sue's reply to the comment since a new version exists. Of course if the first iteration of the comment is viewed, Sue's reply is still valid.

Sue's reply is *dependent* on Bob's comment, but more specifically, the first version of his comment. The act of Bob *revising* his comment implicitly invalidates Sue's comment since the context may have changed. In this particular scenario, the commenting system *should* notify Sue of the update to Bob's comment so that Sue can confirm her comment is still valid or update her comment to align with the changes.

Origins supports dependence through the formation of relationships between components. There are two core attributes, *dependence* and *directed* that influence the behavior of dependence between the start and end components.

### What *is* equality in Origins?

Origins does not impose semantics on equality since it is domain specific. This is articulated in the PROV specification:

> An application that processes PROV data should handle equivalent instances in the same way. This guideline is necessarily imprecise because "in the same way" is application-specific.

Specifically, PROV does not define constraints for identifiers across bundles (in the same document) nor across documents. See the [response to a public comment](http://www.w3.org/2011/prov/wiki/ResponsesToPublicComments#ISSUE-482_.28Bundles_and_IDs.29) regarding this issue.

### So no data structure in Origins is mutable?

Origins does not impose a constraint that entities cannot be mutated, however the recommendation is to only mutate attributes that are not relevant to it's provenance. The suggested pattern for representing an entity that changes over time is to use the specialization relation between a *base* entity and it's revisions.

See the [mutable resources note](http://www.w3.org/2011/prov/wiki/ResponsesToPublicComments#ISSUE-569_.28Mutable_resources.29)

### References

- http://www.w3.org/2011/prov/wiki/ResponsesToPublicComments