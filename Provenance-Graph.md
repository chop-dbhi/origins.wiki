The Origins Provenance Graph contains an implementation of the [W3C PROV Data Model](http://www.w3.org/TR/prov-dm/) specification. The data model defines a set of components which consist of object types and relation types.

Object types are entities, agents, and activities, but all objects support *subtyping* by specifying the `prov:type` attribute. The specification provides a few pre-defined that are common for provenance data.

Relation types link at least two objects together, but may link more objects for added context. A relation is classified as an *influence*, *alternate*, or *membership*. In addition, some of the influence relations represent an *instantaneous event* that occurred between objects which *could* occur again at some other point in time. In contrast, the alternate and membership types are static and can only occur once between objects.
 
Bundles are entities that encapsulate one or more expressions. Since they themselves are entities, provenance can be tracked for bundles as well.

*All attributes that apply to these types are stored as properties on nodes or relationships.*

**[Operational Types](#operational-types)**

- [Namespace](#namespace)
- [Document](#document)
- [Bundle](#bundle)

**[Object Types](#object-types)**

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

**[Examples](#examples)**

- [Document to graph](#document-to-graph)

---

## Operational Types

### Namespace

All objects rely on semantics from one or more namespaces for expressing their attributes.

#### Attributes

- **uri** - The [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier)
- **prefix** - The preferred or default prefix of the namespace

#### Relationships

- `(o)-[:reliesOnSemanticsOf]->(ns:Namespace)` - Relationship that links an object to a namespace it relies on for defining the semantics of one or more properties.

### Document

Document nodes correspond to provenance documents in formats such as PROV-N, PROV-X, or PROV-O. Descriptions that are defined in the document will be associated with the document node.

#### Relationships

- **hadDescription** - Relationship to a provenance description this document defines. This relationship ensures the source of the descriptions imported from documents are not lost. See an [example](#document-to-graph) of how a document/bundle is represented as a graph.

See also [Bundle](#bundle).

### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

Bundles supports the `hadDescription` relationship like [documents](#document) since they are containers for provenance descriptions.

## Object Types

An object is a logical representation of a "permanent" node (permanode) with all linked provenance data. The permanode could be an existing node in the graph (and thus connected to directly) or an independent node whose identity is equal to the node of interest. The latter method is recommended if the permanode is defined by another domain (managed by a separate application/workflow) to ensure the permanode is not deleted.

![Permanode Example](https://raw.githubusercontent.com/cbmi/origins/provenance/diagrams/provenance-permanode.png)

### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

#### Attributes

- **origins:id** - Application-supplied object identifier.
- **origins:uuid** - Auto-generated [UUID](http://en.wikipedia.org/wiki/Uuid) for the object when it is created.
- **origins:sha1** - The SHA1 hash of this object's properties. This is generated based on JSON-encoding of the properties. Note that only non-Origins properties are considered.
- **origins:timestamp** - Time in milliseconds since Epoch this node was created. This should not confused with the time attributes defined in PROV for the Activity, Start, End, Generation, Invalidation and Usage events.

#### Types

Pre-defined entity types for the `prov:type` attribute:

- **prov:Plan** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:plan)
- **prov:Collection** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:collection)
- **prov:EmptyCollection** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:emptyCollection)
- **[prov:Bundle](#bundle)** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:bundle) *(note: although defined here, refer to [Bundle](#bundle) type below for details)*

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

## Relation Types

Although relation types define relationships between objects, they are represented as nodes in the graph since some relation types require the ability to connect more than two objects. This is a requirement of [hypergraphs](http://en.wikipedia.org/wiki/Hypergraph) which support relating multiple objects. The underlying graph implementation such not formally support hyperedges and thus needs to be modeled as a node.

*Note: the relationship between the two primary objects could be defined with the relation node acting as a supplementary, but this is not being introduced to prevent confusion as to which query pattern to rely on.*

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

#### Types

Pre-defined derivation types for the `prov:type` attribute:

- **prov:Revision** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:revision)
- **prov:Quotation** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:quotation)
- **prov:PrimarySource** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:primarySource)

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

## Examples

### Document to Graph

A PROV-N document expressed as a graph (using the Cypher language).

```provn
document
    prefix ex <http://example.org/>

    entity(ex:e)

    bundle ex:b
        activity(ex:a, -, -)
        wasGeneratedBy(ex:e, ex:a, -)
    endBundle
endDocument
```

```cypher
// Ensure all namespaces used by this document are created; the
// prov namespace is implied for the document.
MERGE (ex:Namespace {uri: 'http://example.org'})
MERGE (prov:Namespace {uri: 'http://www.w3.org/ns/prov#'})

// Create nodes and relationships for main provenance data
CREATE
    (e:Entity {`prov:id`: 'e'}),
    (a:Activity {`prov:id`: 'a'}),
    (g:Generation),

    // Link objects to relations
    (g)-[:entity]->(e),
    (g)-[:activity]->(a),

    // Create document
    (d:Document {filename: '/path/to/test.xml'}),
    (b:Bundle {`prov:id`: 'b'}),

    // Link statements to document
    (d)-[:hadDescription {`prov:id`: 'ex'}]->(ex),
    (d)-[:hadDescription {`prov:id`: 'ex:e'}]->(e),
    (d)-[:hadDescription {`prov:id`: 'ex:b'}]->(b),
      
    // Link statements to bundle
    (b)-[:hadDescription {`prov:id`: 'ex:a'}]->(a),
    (b)-[:hadDescription]->(g),

    // Link objects to the namespaces they rely on
    (e)-[:hadSemanticsFrom]->(ex),
    (e)-[:hadSemanticsFrom]->(prov),
    (a)-[:hadSemanticsFrom]->(ex),
    (a)-[:hadSemanticsFrom]->(prov),
    (b)-[:hadSemanticsFrom]->(ex),
    (b)-[:hadSemanticsFrom]->(prov);
```