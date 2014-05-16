The Origins Provenance Graph contains an implementation of the [W3C PROV](http://www.w3.org/TR/prov/) specification.

The components defined in the [PROV-DM](http://www.w3.org/TR/prov-dm/) document are represented as either nodes or edges in the graph. Entities, Agents, and Activities as well as Bundles and Documents are represented as nodes. All relations are defined as binary relationships between their respective object types. In cases where a relation has more than two objects, additional relationships are created between the respective entities. Relation attributes are defined as properties on the primary relationship.

## Core Types

- [Object](#object)
- [Revision](#revision)

## Object Types

- [Entity](#entity)
- [Activity](#activity)
- [Agent](#agent)
- [Bundle](#bundle)

## Multi-tenant Types

- [Namespace](#namespace)
- [Repository](#repository)

### Object

An object is a logical representation of a cumulative set of revisions and related provenance. It consists only of an identifier and is the primary entry point for all of an object's provenance. Note, the Object type is not intended to be used directly as it has no semantics in the PROV data model, but acts as an *interface* for specific object types.

### Revision

A revision is an immutable type that is a representation of an object at some point into time. Revisions are what provenance data is physically tied to, rather than the object itself. Revisions are created whenever an object undergoes the `generation` event.

Also note that when it is mentioned that "two objects are related", what this translates to is "two objects' revisions are related". That is, relationships are not created between objects themselves, but rather the specific revisions that correctly denote the expression.

### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

### Agent

Corresponds to an [agent](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-agent) as defined in the PROV-DM document. As noted in the spec:

> An agent may be a particular type of entity or activity. This means that the model can be used to express provenance of the agents themselves.

This implies an agent is merely a construct based on the how either an entity or activity is being used. However, in this data model agents are treated as independent of entities and activities to prevent ambiguity during lookups.

### Activity

Corresponds to an [activity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-activity) as defined in the PROV-DM document.

### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

Since bundles express relations using a hierarchical notation (e.g. `bundle ex:foo ... endBundle` in PROV-N), the `origins:hadDefinition` relationship type is used to physically express this relationship in the graph.

### Repository

A repository is a named container for objects. Note that revisions, other repositories and namespaces (below) cannot be stored in a repository.

The relationship `origins:hadObject` is used to relate the repository and objects in the graph.

### Namespace

A namespace is a named container for repositories. It is differentiated from a repository by relying on a URI to universally identify itself. The combination of a namespace and repositories provides a convenient way to setup a multi-tenant graph.

The relationship `origins:hadRepository` is used to relate the namespace and repositories in the graph.