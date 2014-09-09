The Origins data model has four primary types:

- **Resource**
- **Component**
- **Relationship**
- **Collection**

The high-level metagraph looks like this:

![Origins Data Model Metagraph](https://cloud.githubusercontent.com/assets/515142/4003046/b3c4d0da-2972-11e4-92c4-bcf3e3575f5c.png)

- Resources contain zero or more components and relationships
- Components and relationships are managed by exactly **one** resource
- Relationships relate two components in some way
- Collections contain one or more resources

In addition to the primary types, Origins includes an implementation of the [W3C PROV data model](http://www.w3.org/TR/prov-dm/) for representing data provenance of these core types.

**[Primary Types](#primary-types)**

- [Resource](#resource)
- [Collection](#collection)
- [Component](#component)
- [Relationship](#relationship)

**[Provenance Types](#provenance-types)**

- Objects
    - [Entity](#entity)
    - [Activity](#activity)
    - [Agent](#agent)
    - [Bundle](#bundle)
- Relations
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

---

## Attributes

Origins defines a tiny set of standard attributes that can be defined on any object for identification and labeling.

Auto-generated attributes:

- `uuid` - An auto-generated random [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier)
- `time` - A auto-generated timestamp in milliseconds when the object is created.

In addition, the following attributes may also be defined:

- `id` - An application-defined identifier of the object. The serves as an alternate identifier during data imports.
- `label` - A human-readable label of the object.
- `description` - A verbose description of the object.
- `type` - A classification type of the object.

### Properties

Most objects will have one or more *properties* that make up the object's content. Properties are defined as a sub-object in the attributes.

### Example

Attributes with properties:

```javascript
{
    "uuid": "abc123",
    "properties": {
        "title": "Something good",
        "body": "..."
    }
}
```

## Primary Types

#### Resource

A resource is a named set of [components](#component) and [relationships](#relationship). All components and relationships are defined and managed by a single resource (the managing resource), but can be referenced by any number of other resources.

In practice, resources are either considered *physical* or *logical*.

*Physical* resources are those that contain components and relationships derived from a physical source, such as a relational database. The components would consist of the database, tables, and columns and the relationships would consist of the foreign key constraints between columns.

*Logical* resources are for ad-hoc purposes and contain a mashup of components from other resources typically with newly defined relationships between them. A common pattern in Origins is taking two or more physical resources and creating a third logical resource that defines *semantic* relationships between the components for application-specific needs.

#### Component

Components make up the primary content of a resource. Each encapsulates some bit of data or information which collectively make up the whole of the resource.

##### Attributes

- `parent` - More often than not, components have a natural hierarchical structure with respective to their defining resource. When a component is created, it's `parent` can be specified which is the UUID of the component it descends from. In the context of Origins, this structure simply provides a way to navigate components within a resource.

#### Relationship

Relationships relate two components.

##### Attributes

- `start` (required) - The UUID of a component node
- `end` (required) - The UUID of a component node
- `direction` - Declares the direction of the edge, either `bidirected`, `directed`, `reverse`, `undirected`. The direction determines whether the a new revision of this edge will be formed when one of the node changes. Given edge `A` &rarr; `B`, if the edge is `directed` (the default) and `A` changes, a new revision of this edge will be formed between `A'` and `B`. When the edge is `bidirected` if `A` or `B` changes this edge will be formed between the new revisions. An `undirected` edge will prevent a new edge from being formed between the nodes.
- `dependence` - Declares the type of dependence between the edge's nodes, either `mutual`, `forward`, `inverse`, or `none`. Which dependence is chosen determines what occurs when either node is *removed*. Given `A` &rarr; `B`, a forward dependence will result in `A` being implicitly removed if `B` is removed. An `inverse` dependence will cause `B` to be implicitly removed if `A` is removed. A `mutual` dependence declares the *other* will be removed regardless of direction. A dependence set to `none` (the default) will not implicitly remove either node.

#### Collection

A collection is a named set of [resources](#resource). Collections can be used for categorizing resources into the domains or industries they apply to, grouping resources used for a project, or arbitrary sets such as a user's *favorites list*.

## Provenance Types

### Objects

#### Entity

Corresponds to an [entity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-entity) as defined in the PROV-DM document.

#### Agent

Corresponds to an [agent](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-agent) as defined in the PROV-DM document. As noted in the spec:

> An agent may be a particular type of entity or activity. This means that the model can be used to express provenance of the agents themselves.

This implies an agent is merely a construct based on the how either an entity or activity is being used. However, in this data model agents are treated as independent of entities and activities to prevent ambiguity during lookups.

#### Activity

Corresponds to an [activity](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-activity) as defined in the PROV-DM document.

#### Bundle

Corresponds to a [bundle](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#term-bundle) as defined in the PROV-DM document.

##### Relationships

- **origins:describes** - Relationship to a provenance description this document defines. This relationship ensures the source of the descriptions imported from documents are not lost.

### Relations

Although relation types define relationships between objects, they are represented as nodes in the graph since some relation types require the ability to connect more than two objects. This is a requirement of [hypergraphs](http://en.wikipedia.org/wiki/Hypergraph) which support connecting multiple objects with one edge.

*For brevity, all code example below omit the `prov:` prefix on the node labels and relationship types.*

#### Generation

Corresponds to [Generation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-generation) as defined in the PROV-DM document.

##### Relationships

- `(:Generation)-[:entity]->(:Entity)`
- `(:Generation)-[:activity]->(:Activity)`

#### Usage

Corresponds to [Usage](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-used) as defined in the PROV-DM document.

##### Relationships

- `(:Usage)-[:activity]->(:Activity)`
- `(:Usage)-[:entity]->(:Entity)`

#### Communication

Corresponds to [Communication](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-communication) as defined in the PROV-DM document.

##### Relationships

- `(:Communication)-[:informed]->(:Activity)`
- `(:Communication)-[:informant]->(:Activity)`

#### Start

Corresponds to [Start](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-start) as defined in the PROV-DM document.

##### Relationships

- `(:Start)-[:activity]->(:Activity)`
- `(:Start)-[:trigger]->(:Entity)`
- `(:Start)-[:starter]->(:Activity)`

#### End

Corresponds to [End](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-end) as defined in the PROV-DM document.

##### Relationships

- `(:End)-[:activity]->(:Activity)`
- `(:End)-[:trigger]->(:Entity)`
- `(:End)-[:ender]->(:Activity)`

#### Invalidation

Corresponds to [Invalidation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-invalidation) as defined in the PROV-DM document.

##### Relationships

- `(:Invalidation)-[:entity]->(:Entity)`
- `(:Invalidation)-[:activity]->(:Activity)`

#### Derivation

Corresponds to [Derivation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-derivation) as defined in the PROV-DM document.

##### Relationships

- `(:Derivation)-[:generatedEntity]->(:Entity)`
- `(:Derivation)-[:usedEntity]->(:Entity)`
- `(:Derivation)-[:activity]->(:Activity)`
- `(:Derivation)-[:generation]->(:Generation)`
- `(:Derivation)-[:usage]->(:Usage)`

#### Attribution

Corresponds to [Attribution](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-attribution) as defined in the PROV-DM document.

##### Relationships

- `(:Attribution)-[:entity]->(:Entity)`
- `(:Attribution)-[:agent]->(:Agent)`

#### Association

Corresponds to [Association](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-association) as defined in the PROV-DM document.

##### Relationships

- `(:Association)-[:activity]->(:Activity)`
- `(:Association)-[:agent]->(:Agent)`
- `(:Association)-[:plan]->(:Plan)`

#### Delegation

Corresponds to [Delegation](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-delegation) as defined in the PROV-DM document.

##### Relationships

- `(:Delegation)-[:delegate]->(:Agent)`
- `(:Delegation)-[:responsible]->(:Agent)`
- `(:Delegation)-[:activity]->(:Activity)`

#### Influence

Corresponds to [Influence](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-influence) as defined in the PROV-DM document.

##### Relationships

- `(:Influence)-[:influencee]->(o)`
- `(:Influence)-[:influencer]->(o)`

#### Alternate

Corresponds to [Alternate](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-alternate) as defined in the PROV-DM document.

Properties: reflexive, transitive, symmetric

##### Relationships

- `(:Alternate)-[:alternate1]->(:Entity)`
- `(:Alternate)-[:alternate2]->(:Entity)`

#### Specialization

Corresponds to [Specialization](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-specialization) as defined in the PROV-DM document.

##### Relationships

- `(:Specialization)-[:specificEntity]->(:Entity)`
- `(:Specialization)-[:generalEntity]->(:Entity)`

#### Membership

Corresponds to [Membership](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#concept-membership) as defined in the PROV-DM document.

##### Relationships

- `(:Membership)-[:collection]->(:Collection)`
- `(:Membership)-[:entity]->(:Entity)`