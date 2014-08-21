Provenance requires immutability in data. In practice, this can modeled in two ways, full representations of the data or a linked list of diffs that must be merged in order.

```javascript
// Diffs
[{a: 1}, {b: 2}, {a: undefined}, {c: 3}, {b: 4}] // => {b: 4, c: 3}

// "Copies"
[{a: 1}, {a: 1, b: 2}, {b: 2}, {b: 2, c: 3}, {b: 4, c: 3}]
```

This is a trade-off between memory and processing. To get a particular version of the data using diffs requires applying the diffs in order from start to target version (position). With copies, this is simply returning the version at the position. Both methods are valid, but each come with a trade-off.

*Origins uses the "copy" approach to reduce complexity in queries and processing.*