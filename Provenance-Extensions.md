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