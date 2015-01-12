Events contain three top-level attributes:

- `time` - The timestamp in milliseconds when the event occurred
- `event` - The event name
- `data` - The data associated with the event. This is event-specific.

Below are the descriptions of the events and the contained data.

## resource-merge

When data is merged into a Resource.

- `resource` - The resource that
- `operations` - An ordered array of operations that took place during the merge.
    - `operation` - The operation that took place in the merge.
        - `model` - The model of the node the operation targeted.
        - `command` - The command used for the operation including `add`, `update`, and `remove`.
        - `attrs` - The attributes of the node.
        - `previous` - The attributes of the previous state of the node for an `update` operation.
        - `diff` - The diff between `attrs` and `previous` that caused an update operation to occur.