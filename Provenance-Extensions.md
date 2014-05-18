The PROV data model is defined with [extensibility in mind](http://www.w3.org/TR/prov-dm/#extensibility-section) for supporting domain-specific needs. Below are extensions defined by Origins to support representing provenance of data elements and models as well organizational structures for access control.

## Namespace

Like PROV, Origins defines a namespace URI and prefix for components defined by Origins.

- URI: http://origins.link/
- Prefix: `origins`

## Components

### Dependence

**Dependence** is the declared dependency of one entity on another. The semantics of this dependency is domain specific.

*Dependence*, written as `origins:wasDependentOn(e2, e1, attrs)` in PROV-N, has:

- `dependent` - The identifier (e2) of the dependent entity
- `dependency` - The identifier (e1) of the entity that is the dependency
- `attributes` - An optional set (attrs) of attribute-value pairs representing additional information about this dependence.

### Target

An entity of type `origins:Relationship` can define a member that is declared a **target** of the relationship. This is a sub-type of [Dependence](#dependence).

*Target*, written as `origins:hadTarget(r, e, attrs)` in PROV-N, has:

- `relationship` - The identifier (r) of the relationship
- `targetEntity` - The identifier (e) of the target member entity
- `attributes` - An optional set (attrs) of attribute-value pairs representing additional information about this target member.

### Source

An entity of type `origins:Relationship` can define a member that is declared a **source** of the relationship. This is a sub-type of [Dependence](#dependence).

*Source*, written as `origins:hadSource(r, e, attrs)` in PROV-N, has:

- `relationship` - The identifier (r) of the relationship
- `sourceEntity` - The identifier (e) of the source member entity
- `attributes` - An optional set (attrs) of attribute-value pairs representing additional information about this source member.

## Types

### `origins:Relationship`

Sub-type of `prov:Collection` that requires at least two members. In addition, the semantics of a relationship member implies the relationship is *undirected*. Alternatively, members related using [hadTarget](#target) or [hadSource](#source) relation result in a *directed* relationship . One constraint of this type is that a relationship **must have** all undirected members or at least one source and at least one target.