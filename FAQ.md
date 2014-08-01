### How does a provenance graph differ from a logging system?

Most logging systems are designed to emit events that are represented as records/tuples, typically written to a [logfile](http://en.wikipedia.org/wiki/Logfile) or database. Logging of this kind is generally intended for high-throughput transactional events where each event is typically isolated. This has a very different purpose from a provenance graph where each event may be connected to multiple distinct objects each of which may be connected to other objects. Furthermore, being in a native graph database, queries can be ran to ask questions or make assertions about the provenance.

These two concepts are not mutually exclusive and possibly complementary. Log records *could* be used to build a provenance graph if the record format is robust enough to prevent ambiguity between objects that are involved.

### How can an object *branch* be modeled in the graph?

The provenance data model defines a derivation relation denoting one entity is derived from another entity in some way. When generating a new entity, the entities it had derived from can be specified which describes it's lineage. When an existing object changes, a new revision is created and the previous is invalidated. A branch is similar except the generated revision is of a separate object.

For example, if object `A` has two revisions `a1` and `a2`, object `B` could be defined with `b1` deriving from `a2`. Although `B` is derived from `A` provenance is stored independently for `A` and `B`.

### Can provenance be used for data modeling?

No. Provenance is about the *activities involved in producing, influencing, or delivering a piece of data or a thing*.