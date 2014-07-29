Origins defines a JSON-serializable format for representing resources. It contains four top-level attributes:

- **version** - Format version. This should be specified to prevent backwards compatibility issues across versions of the format.
- **resource** (required) - An object containing the attributes of the resource itself.
- **components** - A map of components where keys are the stable component IDs and the values are objects containing the component attributes.
- **relationships** - A map of relationships where keys are the stable relationship IDs and the values are objects containing the relationship attributes.

**General Attributes**

General attributes apply to the resource, components, and relationships objects. These attributes are interpreted by Origins for use in identification and indexing.

- **id** (required) - The supplied identifier of the entity.
- **label** - The human-readable label of the entity.
- **description** - The verbose description of the entity.
- **properties** - An object of domain-specific property/value pairs.

**Component Attributes**

- **type** - Declared type of the component such as *Database*, *File*, *Service*, *Column*, etc.
- **parent** - ID of the structural parent of the current component.

**Relationship Attributes**

- **type** - Relationship type between the start and end components.
- **start** - ID of the start component
- **end** - ID of the end component

## Format

```javascript
{
    "version": 1.0,
    "resource": {
        "id": "...",
        "label": "..."
    },
    "components": {
        <id>: {
            "label": "...",
            "type": "...",
            "properties": {...}
        },
        ...
    },
    "relationships": {
        <id>: {
            "label": "...",
            "type": "...",
            "start": <component id>,
            "end": <component id>,
            "properties": {...}
        },
        ...
    }
}
```

## Example

*Note: since the ID is used as the key for the `components` and `relationship` maps, the `id` does not need to be supplied in the attributes.*