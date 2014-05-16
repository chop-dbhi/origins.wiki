**Modeling and handling dependent entities**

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