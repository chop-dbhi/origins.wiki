- [Asserting dependent entities](#asserting-dependent-entities)
- [The default namespace](#the-default-namespace)
- [Equivalence is application specific](#equivalence-is-application-specific)
- [Entity "mutability"](#entity-mutability)
- [References](#references)

### Asserting dependent entities

Most commenting systems allow comments to be edited in-place. The following common scenario describes how editing a comment effectively *corrupts* replies.

- Bob writes comment
- Sue replies to comment
- Bob edits comment with non-trivial changes
- Bill reads the comment and reply
- Sue's reply does not make sense to Bill

Although Bob performed a bad practice of making a non-trivial edit to an existing comment, he may not have seen any replies and assumed it was acceptable to change. These *race conditions* happen all the time since events happen concurrently in the real world.

Provenance data is by definition immutable and thus changes to an *existing* entity is impossible. An *update* in provenance speak is a logical concept and results in a new derivation of the entity. The above scenario can be more explicitly represented with times:

- Bob writes comment(8:20)
- Sue replies(8:27) to comment(8:20)
- Bob edits(8:28) comment(8:20) with non-trivial changes
- Bill reads the comment(8:28) and reply(8:27)
- Sue's reply(8:27) does not make sense to Bill

It's clear why Sue's reply may not make sense to Bill since he read it after Bob's edit. Bob's edit invalidates his previous comment and implicitly invalidates Sue's reply to the comment since a new version exists. Of course if the first iteration of the comment is viewed, Sue's reply is still valid.

### The default namespace

Attributes, identifiers, and values in a provenance document have qualified names which bounds them to the namespace of their prefix. Namespaces are [defined for a document](http://www.w3.org/TR/2013/REC-prov-dm-20130430/#dfn-defaultNamespaceDeclaration) with an optional prefix. Namespaces not bound to a prefix are considered the *default namespace(s)*.

### Equivalence is application specific

> An application that processes PROV data should handle equivalent instances in the same way. This guideline is necessarily imprecise because "in the same way" is application-specific.

Specifically, PROV does not define constraints for identifiers across bundles (in the same document) nor across documents. See the [response to a public comment](http://www.w3.org/2011/prov/wiki/ResponsesToPublicComments#ISSUE-482_.28Bundles_and_IDs.29) regarding this issue.

### Entity "mutability"

PROV does not impose a constraint that entities cannot be mutated, however the recommendation is to only mutate attributes that are not relevant to it's provenance. The suggested pattern for representing an entity that changes over time is to use the specialization relation between a *base* entity and it's revisions.

See the [mutable resources note](http://www.w3.org/2011/prov/wiki/ResponsesToPublicComments#ISSUE-569_.28Mutable_resources.29)

### References

- http://www.w3.org/2011/prov/wiki/ResponsesToPublicComments