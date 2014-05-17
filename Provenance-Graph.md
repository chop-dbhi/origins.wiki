The Origins Provenance Graph contains an implementation of the [W3C PROV](http://www.w3.org/TR/prov/) specification.

The components defined in the [PROV-DM](http://www.w3.org/TR/prov-dm/) document are represented as either nodes or edges in the graph. Entities, Agents, and Activities as well as Bundles and Documents are represented as nodes. All relations are defined as binary relationships between their respective object types. In cases where a relation has more than two objects, additional relationships are created between the respective entities. Relation attributes are defined as properties on the primary relationship.

**[Core Types](#core-types)**

- [Object](#object)
- [Revision](#revision)

**[Object Types](#object-types)**

- [Entity](#entity)
- [Activity](#activity)
- [Agent](#agent)
- [Bundle](#bundle)

**[Multi-Tenant Types](#multi-tenant-types)**

- [Namespace](#namespace)
- [Repository](#repository)

**[Relationships](#relationships)**

- [wasGeneratedBy](#wasGeneratedBy)
- [wasInformedBy](#wasInformedBy)
- [wasStartedBy](#wasStartedBy)
- [wasEndedBy](#wasEndedBy)
- [wasInvalidatedBy](#wasInvalidatedBy)
- [wasDerivedFrom](#wasDerivedFrom)
- [wasAttributedTo](#wasAttributedTo)
- [wasAssociatedWith](#wasAssociatedWith)
- [wasInfluencedBy](#wasInfluencedBy)
- [alternateOf](#alternateOf)
- [specializationOf](#specializationOf)
- [actedOnBehalfOf](#actedOnBehalfOf)
- [used](#used)
- [hadMember](#hadMember)
- [hadDefinition](#hadDefinition)
- [hadObject](#hadObject)
- [hadRepository](#hadRepository)

---

## Core Types

### Object

An object is a logical representation of a cumulative set of revisions and related provenance. It consists only of an identifier and is the primary entry point for all of an object's provenance. Note, the Object type is not intended to be used directly as it has no semantics in the PROV data model, but acts as an *interface* for specific object types.

### Revision

A revision is an immutable type that is a representation of an object at some point into time. Revisions are what provenance data is physically tied to, rather than the object itself. Revisions are created whenever an object undergoes the generation event.

Also note that when it is mentioned that "two objects are related", what this translates to is "two objects' revisions are related". That is, relationships are not created between objects themselves, but rather the specific revisions that correctly denote the expression.

## Object Types

### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

#### Types

- Revision
- Quotation
- PrimarySource
- Plan
- Collection
- EmptyCollection
- [Relationship](#relationship)* *represented explicitly*
- [Bundle](#bundle)* *represented explicitly*

### Agent

Corresponds to an [agent](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-agent) as defined in the PROV-DM document. As noted in the spec:

> An agent may be a particular type of entity or activity. This means that the model can be used to express provenance of the agents themselves.

This implies an agent is merely a construct based on the how either an entity or activity is being used. However, in this data model agents are treated as independent of entities and activities to prevent ambiguity during lookups.

#### Types

- Person
- Organization
- SoftwareAgent

### Activity

Corresponds to an [activity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-activity) as defined in the PROV-DM document.

### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

Since bundles express relations using a hierarchical notation (e.g. `bundle ex:foo ... endBundle` in PROV-N), the [hadDefinition](#hadDefinition) relationship type is used to physically express this relationship in the graph.

## Multi-Tenant Types

### Repository

A repository is a named container for objects. Note that revisions, other repositories and namespaces (below) cannot be stored in a repository.

The relationship [hadObject](#hadObject) is used to relate the repository and objects in the graph.

### Namespace

A namespace is a named container for repositories. It is differentiated from a repository by relying on a URI to universally identify itself. The combination of a namespace and repositories provides a convenient way to setup a multi-tenant graph.

The relationship [hadRepository](#hadRepository) is used to relate the namespace and repositories in the graph.

## Relationships

### wasGeneratedBy

Corresponds to [wasGeneratedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-generation) as defined in the PROV-DM document.

### wasInvalidatedBy

Corresponds to [wasInvalidatedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-invalidation) as defined in the PROV-DM document.

### wasStartedBy

Corresponds to [wasStartBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-start) as defined in the PROV-DM document.

### wasEndedBy

Corresponds to [wasEndedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-end) as defined in the PROV-DM document.

### wasDerivedFrom

Corresponds to [wasDerivationBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-derivation) as defined in the PROV-DM document.

### wasAttributedTo

Corresponds to [wasAttributedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-attribution) as defined in the PROV-DM document.

### wasInformedBy

Corresponds to [wasInformedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-communication) as defined in the PROV-DM document.

### wasAssociatedWith

Corresponds to [wasAssociatedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-association) as defined in the PROV-DM document.

### wasInfluencedBy

Corresponds to [wasInfluencedBy](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-influence) as defined in the PROV-DM document.

### alternateOf

Corresponds to [alternateOf](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-alternate) as defined in the PROV-DM document.

### specializationOf

Corresponds to [specializationOf](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-specialization) as defined in the PROV-DM document.

### actedOnBehalfOf

Corresponds to [actedOnBehalfOf](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-delegation) as defined in the PROV-DM document.

### used

Corresponds to [used](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-used) as defined in the PROV-DM document.

### hadMember

Corresponds to [hadMember](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-membership) as defined in the PROV-DM document.

### hadDefinition

### hadObject

### hadRepository