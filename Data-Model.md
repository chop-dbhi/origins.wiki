The Origins data model is a superset of the [W3C PROV data model](http://www.w3.org/TR/prov-dm/) which provides structure for representing provenance data. The data model defines Component and Relationship types that are sub-types of the PROV Entity type as well as Resource and Collection types for organization purposes.

## PROV Data Model Introduction

Object types are entities, agents, and activities, but all objects support *subtyping* by specifying the `prov:type` attribute. The specification provides a few pre-defined types that are common for provenance data.

PROV relation types link at least two objects together, but may link more objects for added context. A relation is classified as an *influence*, *alternate*, or *membership*. In addition, some of the influence relations represent an *instantaneous event* that occurred between objects which *could* occur again at some other point in time. In contrast, the alternate and membership types are static and can only occur once between objects.
 
Bundles are entities that encapsulate one or more expressions. Since they themselves are entities, provenance can be tracked for bundles as well.

*All attributes that apply to these types are stored as properties on nodes or relationships.*

**[Object Attributes](#object-attributes)**

- [Properties](#properties)

**[Operational Types](#operational-types)**

- [Resource](#resource)
- [Collection](#collection)
- [Document](#document)
- [Bundle](#bundle)

**[Object Types](#object-types)**

- [Component](#component)
- [Relationship](#relationship)
- [Entity](#entity)
- [Activity](#activity)
- [Agent](#agent)

**[Relation Types](#relation-types)**

- [Generation](#generation)
- [Usage](#usage)
- [Communication](#communication)
- [Start](#start)
- [End](#end)
- [Invalidation](#invalidation)
- [Derivation](#derivation)
- [Attribution](#attribution)
- [Association](#association)
- [Delegation](#delegation)
- [Influence](#influence)
- [Alternate](#alternate)
- [Specialization](#specialization)
- [Membership](#membership)
- [Dependence](#dependence)

---

## Object Attributes

Attributes that apply to all objects. These attributes are used by Origins for use in identification and indexing. Object-specific constraints or semantics are discussed in the object's section. *Attributes names are prefixed with `origins:`, but left out here for brevity.*

- **id** - A natural identifier of the object.
- **uuid** - An auto-generated random UUID for the object.
- **label** - A human-readable label of the object.
- **description** - A verbose description of the object.
- **type** - A classification type of the object.

Changes to the above attributes does not result in a new revision to be created for objects that have their provenance being tracked.

### Properties

In addition to the core attributes above, objects can have any number of other attributes which are referred to as the *properties* of the object. The semantics of the application declares that a change in the properties will cause a new revision of that object to be created.

## Operational Types

### Resource

*Provenance is not tracked for this type.*

A resource is a named set of [components](#component) and [relationships](#relationship). All components and relationships are managed by a single resource (the managing resource), but can be included by any number of other resources.

There are two general types of resources: physical and logical.

*Physical* resources are those that contain components and relationships derived from a physical source, such as a relational database. The components would consist of the database, tables, and columns and the relationships would consist of the foreign key constraints between columns.

*Logical* resources are for ad-hoc purposes and contain a mashup of components from other resources typically with newly defined relationships between them. A common pattern in Origins is taking two or more physical resources and creating a third logical resource that defines *semantic* relationships between the components for application-specific needs.

### Collection

*Provenance is not tracked for this type.*

A collection is a named set of [resources](#resource). Collections can be used for categorizing resources into the domains or industries they apply to, grouping resources used for a project, or arbitrary sets such as a user's *favorites list*.
### Document

**Work-in-progress (WIP)**

The Document type correspond to provenance documents in formats such as PROV-N, PROV-X, or PROV-O. Descriptions that are defined in the document will be associated with the document.

#### Relationships

- **origins:describes** - Relationship to a provenance description this document defines. This relationship ensures the source of the descriptions imported from documents are not lost.

See also [Bundle](#bundle).

### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

Bundles supports the `origins:describes` relationship like [documents](#document) since they are containers for provenance descriptions.

## Object Types

### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

### Agent

Corresponds to an [agent](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-agent) as defined in the PROV-DM document. As noted in the spec:

> An agent may be a particular type of entity or activity. This means that the model can be used to express provenance of the agents themselves.

This implies an agent is merely a construct based on the how either an entity or activity is being used. However, in this data model agents are treated as independent of entities and activities to prevent ambiguity during lookups.

### Activity

Corresponds to an [activity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-activity) as defined in the PROV-DM document.

## Relation Types

Although relation types define relationships between objects, they are represented as nodes in the graph since some relation types require the ability to connect more than two objects. This is a requirement of [hypergraphs](http://en.wikipedia.org/wiki/Hypergraph) which support connecting multiple objects with one edge.

*For brevity, all code example below omit the `prov:` prefix on the node labels and relationship types.*

### Generation

Corresponds to [Generation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-generation) as defined in the PROV-DM document.

#### Relationships

- `(:Generation)-[:entity]->(:Entity)`
- `(:Generation)-[:activity]->(:Activity)`

### Usage

Corresponds to [Usage](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-used) as defined in the PROV-DM document.

#### Relationships

- `(:Usage)-[:activity]->(:Activity)`
- `(:Usage)-[:entity]->(:Entity)`

### Communication

Corresponds to [Communication](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-communication) as defined in the PROV-DM document.

#### Relationships

- `(:Communication)-[:informed]->(:Activity)`
- `(:Communication)-[:informant]->(:Activity)`

### Start

Corresponds to [Start](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-start) as defined in the PROV-DM document.

#### Relationships

- `(:Start)-[:activity]->(:Activity)`
- `(:Start)-[:trigger]->(:Entity)`
- `(:Start)-[:starter]->(:Activity)`

### End

Corresponds to [End](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-end) as defined in the PROV-DM document.

#### Relationships

- `(:End)-[:activity]->(:Activity)`
- `(:End)-[:trigger]->(:Entity)`
- `(:End)-[:ender]->(:Activity)`

### Invalidation

Corresponds to [Invalidation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-invalidation) as defined in the PROV-DM document.

#### Relationships

- `(:Invalidation)-[:entity]->(:Entity)`
- `(:Invalidation)-[:activity]->(:Activity)`

### Derivation

Corresponds to [Derivation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-derivation) as defined in the PROV-DM document.

#### Relationships

- `(:Derivation)-[:generatedEntity]->(:Entity)`
- `(:Derivation)-[:usedEntity]->(:Entity)`
- `(:Derivation)-[:activity]->(:Activity)`
- `(:Derivation)-[:generation]->(:Generation)`
- `(:Derivation)-[:usage]->(:Usage)`

### Attribution

Corresponds to [Attribution](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-attribution) as defined in the PROV-DM document.

#### Relationships

- `(:Attribution)-[:entity]->(:Entity)`
- `(:Attribution)-[:agent]->(:Agent)`

### Association

Corresponds to [Association](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-association) as defined in the PROV-DM document.

#### Relationships

- `(:Association)-[:activity]->(:Activity)`
- `(:Association)-[:agent]->(:Agent)`
- `(:Association)-[:plan]->(:Plan)`

### Delegation

Corresponds to [Delegation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-delegation) as defined in the PROV-DM document.

#### Relationships

- `(:Delegation)-[:delegate]->(:Agent)`
- `(:Delegation)-[:responsible]->(:Agent)`
- `(:Delegation)-[:activity]->(:Activity)`

### Influence

Corresponds to [Influence](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-influence) as defined in the PROV-DM document.

#### Relationships

- `(:Influence)-[:influencee]->(o)`
- `(:Influence)-[:influencer]->(o)`

### Alternate

Corresponds to [Alternate](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-alternate) as defined in the PROV-DM document.

Properties: reflexive, transitive, symmetric

#### Relationships

- `(:Alternate)-[:alternate1]->(:Entity)`
- `(:Alternate)-[:alternate2]->(:Entity)`

### Specialization

Corresponds to [Specialization](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-specialization) as defined in the PROV-DM document.

#### Relationships

- `(:Specialization)-[:specificEntity]->(:Entity)`
- `(:Specialization)-[:generalEntity]->(:Entity)`

### Membership

Corresponds to [Membership](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-membership) as defined in the PROV-DM document.

#### Relationships

- `(:Membership)-[:collection]->(:Collection)`
- `(:Membership)-[:entity]->(:Entity)`

### Dependence

*Origins extension*

Corresponds to [Dependence](https://github.com/cbmi/origins/wiki/Provenance-Extensions#dependence) as defined by Origins.

#### Relationships

- `(:Dependence)-[:dependent]->(:Entity)`
- `(:Dependence)-[:dependency]->(:Entity)`