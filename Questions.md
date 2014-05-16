### Object-centric

*Most of queries will go through the object's entities, e.g. `(o:Object)<-[:specializationOf]-(e:Entity)-[r]-(a:Activity)`*

- How *active* is this object?
    - General timeline
- How often does an object change?
    - Lifecycle; generation/invalidation events
- How frequently is the object used?
    - Group by entity (used at various times)
- Who *touched* the object?
    - Agents who were associated with the generation/invalidation events
- Who are *attributed* to the object?
    - Agents attributed to any entity version
- Who *influenced* the object?
    - Agents who touched or are attributed to the object
- What objects have influenced this object?
    - Objects used during generation/invalidation