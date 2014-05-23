The Origins Provenance Graph contains an implementation of the [W3C PROV Data Model](http://www.w3.org/TR/prov-dm/) specification. The data model defines a set of components which consist of object types and relation types.

Object types are entities, agents, and activities, but all objects support *subtyping* by specifying the `prov:type` attribute. The specification provides a few pre-defined that are common for provenance data.

Relation types link at least two objects together, but may link more objects for added context. A relation is classified as an *influence*, *alternate*, or *membership*. In addition, some of the influence relations represent an *instantaneous event* that occurred between objects which *could* occur again at some other point in time. In contrast, the alternate and membership types are static and can only occur once between objects.
 
Bundles are entities that encapsulate one or more expressions. Since they themselves are entities, provenance can be tracked for bundles as well.

*All attributes that apply to these types are stored as properties on nodes or relationships.*

**[Core Types](#core-types)**

- [Object](#object)
- [Namespace](#namespace)

**[Object Types](#object-types)**

- [Entity](#entity)
- [Activity](#activity)
- [Agent](#agent)
- [Bundle](#bundle)
- [Document](#document)
- [Repository](#repository)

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

**[Examples](#examples)**

- [Document to graph](#document-to-graph)

---

## Core Types

### Object

An object is a logical representation of a cumulative set of revisions and related provenance. It consists only of an identifier and is the primary entry point for all of an object's provenance. Note, the *Object* type is not intended to be used directly as it has no semantics in the PROV data model, but acts as an *interface* for specific object types.

#### Attributes

- **origins:id** - Application-supplied object identifier that can be used for identification of objects in some context. The semantics and uniqueness of this identifier are not defined.
- **origins:uuid** - Auto-generated [UUID](http://en.wikipedia.org/wiki/Uuid) for the object when it is created.
- **origins:namespace** - The declared namespace of this object. Although `origins:id` could be qualified URI, the namespace could be ambiguous if the term is not defined at the root of the domain. For example, a URI of *http://example.org/foo/bar* could have a namespace and ID of *http://example.org/* and *foo/bar* or *http://example.org/foo/* and *bar*.
- **origins:sha1** - The SHA1 hash of this object's properties. This is generated based on JSON-encoding of the properties. Note that only non-Origins properties are considered.
- **origins:timestamp** - Time in milliseconds since Epoch. This should not confused with the time attributes defined in PROV for the Activity, Start, End, Generation, Invalidation and Usage events. If the prior times are not specified, this timestamp *could* be used as a rule of thumb for when an activity or event occurred, but should not be relied on.

### Namespace

All objects rely on semantics from one or more namespaces for expressing their attributes. Unprefixed attributes are considered *unbound* and their semantics are unknown.

#### Attributes

- **uri** - The [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier)
- **prefix** - The preferred or default prefix of the namespace

#### Relationships

- `(o)-[:reliesOnSemanticsOf]->(ns:Namespace)` - Relationship that links an object to a namespace it relies on for defining the semantics of one or more properties.

## Object Types

### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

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

### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

#### Relationships

- **hadDescription** - Relationship to an object or namespace denoting the [bundle](#bundle) has a description of the object.

This relationship makes it possible to import provenance documents and record the structure. The following PROV-N example can expressed as a Cypher statement:

See an [example](#document-to-graph) of how a document/bundle is represented as a graph.

### Document

Document nodes correspond to provenance documents in formats such as PROV-N, PROV-X, or PROV-O. Descriptions that are defined in the document will be associated with the document node with properties about the structure with respect to the document (such as the ordering of statements).

See [Bundle](#bundle) for how descriptions are linked to the document.

### Repository

A repository is a named container for objects. Note that revisions, other repositories and namespaces (below) cannot be stored in a repository.

#### Relationships

- **hadObject** - Relation between a [repository](#repository) and an [object](#object) denoting the object is contained in the repository.

## Relation Types

Although relation types define relationships between objects, they are represented as nodes in the graph since some relation types require the ability to connect more than two objects. This is a requirement of [hypergraphs](http://en.wikipedia.org/wiki/Hypergraph) which support relating multiple objects. The underlying graph implementation such not formally support hyperedges and thus needs to be modeled as a node.

*Note: the relationship between the two primary objects could be defined with the relation node acting as a supplementary, but this is not being introduced to prevent confusion as to which query pattern to rely on.*

### Generation

Corresponds to [Generation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-generation) as defined in the PROV-DM document.

#### Relationships

- `(:Generation)<-[:entityOf]-(e:Entity)`
- `(:Generation)<-[:activityOf]-(a:Activity)`

### Usage

Corresponds to [Usage](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-used) as defined in the PROV-DM document.

#### Relationships

- `(:Usage)<-[:activityOf]-(a:Activity)`
- `(:Usage)<-[:entityOf]-(e:Entity)`

### Communication

Corresponds to [Communication](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-communication) as defined in the PROV-DM document.

#### Relationships

- `(:Communication)<-[:informedBy]-(a2:Activity)`
- `(:Communication)<-[:informantOf]-(a1:Activity)`

### Start

Corresponds to [Start](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-start) as defined in the PROV-DM document.

#### Relationships

- `(:Start)<-[:activityOf]-(a2:Activity)`
- `(:Start)<-[:triggerOf]-(e:Entity)`
- `(:Start)<-[:starterOf]-(a1:Activity)`

### End

Corresponds to [End](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-end) as defined in the PROV-DM document.

#### Relationships

- `(:End)<-[:activityOf]-(a2:Activity)`
- `(:End)<-[:triggerOf]-(e:Entity)`
- `(:End)<-[:enderOf]-(a1:Activity)`

### Invalidation

Corresponds to [Invalidation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-invalidation) as defined in the PROV-DM document.

#### Relationships

- `(:Invalidation)<-[:entityOf]-(e:Entity)`
- `(:Invalidation)<-[:activityOf]-(a:Activity)`

### Derivation

Corresponds to [Derivation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-derivation) as defined in the PROV-DM document.

#### Types

Pre-defined derivation types for the `prov:type` attribute:

- **prov:Revision** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:revision)
- **prov:Quotation** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:quotation)
- **prov:PrimarySource** - [spec](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-prov:primarySource)

#### Relationships

- `(:Derivation)<-[:generatedEntityOf]-(e2:Entity)`
- `(:Derivation)<-[:usedEntityOf]-(e1:Entity)`
- `(:Derivation)<-[:activityOf]-(a:Activity)`
- `(:Derivation)<-[:generationOf]-(g2:Generation)`
- `(:Derivation)<-[:usageOf]-(u1:Usage)`

### Attribution

Corresponds to [Attribution](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-attribution) as defined in the PROV-DM document.

#### Relationships

- `(:Attribution)<-[:entityOf]-(e:Entity)`
- `(:Attribution)<-[:agentOf]-(ag:Agent)`

### Association

Corresponds to [Association](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-association) as defined in the PROV-DM document.

#### Relationships

- `(:Association)<-[:activityOf]-(a:Activity)`
- `(:Association)<-[:agentOf]-(ag:Agent)`
- `(:Association)<-[:planOf]-(pl:Plan)`

### Delegation

Corresponds to [Delegation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-delegation) as defined in the PROV-DM document.

#### Relationships

- `(:Delegation)<-[:delegateOf]-(ag2:Agent)`
- `(:Delegation)<-[:responsibleOf]-(ag1:Agent)`
- `(:Delegation)<-[:activityOf]-(a:Activity)`

### Influence

Corresponds to [Influence](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-influence) as defined in the PROV-DM document.

#### Relationships

- `(:Influence)<-[:influenceeOf]-(o)`
- `(:Influence)<-[:influencerOf]-(o)`

### Alternate

Corresponds to [Alternate](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-alternate) as defined in the PROV-DM document.

Properties: reflexive, transitive, symmetric

#### Relationships

- `(:Alternate)<-[:alternateOf]-(e:Entity)` (this is the same for both entities involved since the relationship is symmetric)

#### Patterns

**Alternates of entity**

```cypher
MATCH (e:Entity)-[:alternateOf]->(:Alternate)<-[:alternateOf]-(x:Entity)
RETURN x
```

### Specialization

Corresponds to [Specialization](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-specialization) as defined in the PROV-DM document.

#### Relationships

- `(:Specialization)<-[:specificEntityOf]-(e:Entity)`
- `(:Specialization)<-[:generalEntityOf]-(e:Entity)`

#### Patterns

**Sibling specializations**

```cypher
MATCH (i:Entity)-[:specificEntityOf]->(:Specialization)<-[:generalEntityOf]-(:Entity)-[:generalEntityOf]->(:Specialization)<-[:specificEntityOf]-(x:Entity)
RETURN x
```

### Membership

Corresponds to [Membership](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-membership) as defined in the PROV-DM document.

When used with a [Relationship](#relationship), this denotes an undirected relationship with the member.

#### Relationships

- `(:Membership)<-[:collectionOf]-(c:Collection)`
- `(:Membership)<-[:entityOf]-(e:Entity)`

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
MERGE
    (ex:Namespace {uri: 'http://example.org'}),
    (prov:Namespace {uri: 'http://www.w3.org/ns/prov#'})

// Create nodes and relationships for main provenance data
CREATE
    (e:Entity {`prov:id`: 'e'}),
    (a:Activity {`prov:id`: 'a'}),
    (g:Generation),

    // Link objects to relations
    (e)-[:entityOf]->(g),
    (a)-[:activityOf]->(g),

    // Create document
    (d:Document, {filename: '/path/to/test.xml'}),
    (b:Bundle {`prov:id`: 'b'}),

    // Link statements to document
    (d)-[:hadDescription {`prov:id`: 'ex'}]->(n),
    (d)-[:hadDescription {`prov:id`: 'e'}]->(e),
    (d)-[:hadDescription {`prov:id`: 'b'}]->(b),
      
    // Link statements to bundle
    (b)-[:hadDescription {`prov:id`: 'a'}]->(a),
    (b)-[:hadDescription {`prov:id`: 'g'}]->(g),

    // Finally, link objects to the namespaces they rely on. The prefix
    // is specified on the relationship since different prefixes may be
    // used for the same namespace.
    (e)-[:semanticsRelyOn {prefix: 'ex'}]->(ex),
    (e)-[:semanticsRelyOn {prefix: 'prov'}]->(prov),
    (a)-[:semanticsRelyOn {prefix: 'ex'}]->(ex),
    (a)-[:semanticsRelyOn {prefix: 'prov'}]->(prov),
    (b)-[:semanticsRelyOn {prefix: 'ex'}]->(ex),
    (b)-[:semanticsRelyOn {prefix: 'prov'}]->(prov);
```