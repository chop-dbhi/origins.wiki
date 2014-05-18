The Origins Provenance Graph contains an implementation of the [W3C PROV](http://www.w3.org/TR/prov/) specification.

The components defined in the [PROV-DM](http://www.w3.org/TR/prov-dm/) document are represented as either nodes or relationships in the graph. Entities, Agents, and Activities as well as Bundles and Documents are represented as nodes. All relations are defined as binary relationships between their respective object types. In cases where a relation has more than two objects, additional relationships are created between the respective entities. Relation attributes are defined as properties on the primary relationship.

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

- [wasGeneratedBy](#wasgeneratedby)
- [wasInformedBy](#wasinformedby)
- [wasStartedBy](#wasstartedby)
- [wasEndedBy](#wasendedby)
- [wasInvalidatedBy](#wasinvalidatedby)
- [wasDerivedFrom](#wasderivedfrom)
- [wasAttributedTo](#wasattributedto)
- [wasAssociatedWith](#wasassociatedwith)
- [wasInfluencedBy](#wasinfluencedby)
- [alternateOf](#alternateof)
- [specializationOf](#specializationof)
- [actedOnBehalfOf](#actedonbehalfof)
- [used](#used)
- [hadMember](#hadmember)
- [hadSource](#hadsource)
- [hadTarget](#hadtarget)
- [hadExpression](#hadexpression)
- [hadObject](#hadobject)
- [hadRepository](#hadrepository)

---

## Core Types

### Object

An object is a logical representation of a cumulative set of revisions and related provenance. It consists only of an identifier and is the primary entry point for all of an object's provenance. Note, the *Object* type is not intended to be used directly as it has no semantics in the PROV data model, but acts as an *interface* for specific object types.

#### Attributes

- **origins:id** - The identifier of the object which must be a string.
- **origins:uuid** - Auto-generated [UUID](http://en.wikipedia.org/wiki/Uuid) for the object when first created.
- **origins:uri** - An optional absolute canonical URI. If not defined, the absolute URI will be constructed based on the namespace, repository, and id of this object.

### Revision

A revision is an immutable type that is a representation of an object at some point into time. Revisions are what provenance data is physically tied to, rather than the object itself. Revisions are created whenever an object undergoes the generation event.

Also note that when it is mentioned that "two objects are related", what this translates to is "two objects' revisions are related". That is, relationships are not created between objects themselves, but rather the specific revisions that correctly denote the expression.

#### Attributes

- **prov:type** - Corresponds to the [prov:type](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-attribute-type) attribute.
- **origins:timestamp** - Time in milliseconds since Epoch. This should not confused with the time attributes defined in PROV for the Activity, Start, End, Generation, Invalidation and Usage components. If the prior times are not specified, this timestamp *could* be used as a rule of thumb for when an activity or event occurred, but should not be relied on.

## Object Types

### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

#### Types

Pre-defined entity types for the `prov:type` attribute:

- **prov:Plan** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:plan)
- **prov:Collection** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:collection)
- **prov:EmptyCollection** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:emptyCollection)
- **[prov:Bundle](#bundle)** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:bundle)
- **[origins:Relationship](#relationship)**

### Agent

Corresponds to an [agent](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-agent) as defined in the PROV-DM document. As noted in the spec:

> An agent may be a particular type of entity or activity. This means that the model can be used to express provenance of the agents themselves.

This implies an agent is merely a construct based on the how either an entity or activity is being used. However, in this data model agents are treated as independent of entities and activities to prevent ambiguity during lookups.

#### Types

Pre-defined agent types for the `prov:type` attribute:

- **prov:Person** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:person)
- **prov:Organization** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:organization)
- **prov:SoftwareAgent** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:softwareAgent)

### Activity

Corresponds to an [activity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-activity) as defined in the PROV-DM document.

### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

Since bundles use a hierarchical notation (e.g. `bundle ex:foo ... endBundle` in PROV-N) to contain expressions, the [hadExpression](#hadexpression) relationship type is used to physically express this relationship in the graph.

### Relationship

Sub-type of [prov:Collection](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:collection) that requires at least two members.

The semantics of a relationship having members with the standard [hadMember](#hadmember) relation denotes the relationship is undirected. Alternatively, members related using [hadTarget](#hadtarget) or [hadSource](#hadsource) relation denotes a directed relationship.

One constraint of this type is that a relationship must have either all undirected members or all directed members with at least one source and one target.

## Multi-Tenant Types

### Repository

A repository is a named container for objects. Note that revisions, other repositories and namespaces (below) cannot be stored in a repository.

The relationship [hadObject](#hadobject) is used to relate the repository and objects in the graph.

### Namespace

A namespace is a named container for repositories. It is differentiated from a repository by relying on a URI to universally identify itself. The combination of a namespace and repositories provides a convenient way to setup a multi-tenant graph.

The relationship [hadRepository](#hadrepository) is used to relate the namespace and repositories in the graph.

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

#### Types

Pre-defined derivation types for the `prov:type` attribute:

- **prov:Revision** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:revision)
- **Quotation** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:quotation)
- **PrimarySource** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:primarySource)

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

When used with a [Relationship](#relationship), this denotes an undirected relationship with the member.

### hadTarget

Sub-type of [hadMember](#hadmember) used between a [Relationship](#relationship) and member and denoting a forward-directed relationship.

### hadSource

Sub-type of [hadMember](#hadMember) used between a [Relationship](#relationship) and member and denoting a reverse-directed relationship.

### hadExpression

Relation between a [Bundle](#bundle) and an object denoting the object had been expressed in the bundle for objects imported from one of the PROV defined formats.

### hadObject

Relation between a [Repository](#repository) and an [Object](#object) denoting the object is contained in the repository.

### hadRepository

Relation between a [Namespace](#namespace) and a [Repository](#repository) denoting the repository is defined under the namespace.