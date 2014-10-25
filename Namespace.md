The namespace of terminologies Origins uses.

- The official prefix is `origins`.
- The official namespace is http://origins.link/ns# (which currently redirects to this page).

---

<h3 id="Occurrent"><a href="#Occurrent">Occurrent</a></h3>

- Added: 0.9
- Context: *All*

An occurrent is stateless instance identified by it's attributes. It is also referred to as a revision of a [Continuant](#Continuant).

<h3 id="Continuant"><a href="#Continuant">Continuant</a></h3>

- Added: 0.9
- Context: *All*

A continuant retains its identity regardless if it's state and relations change over time. It is also referred to as a series of [occurrents](#Occurrent).

<h3 id="concept"><a href="#concept">concept</a></h3>

- Added: 0.9
- Context: Loader

A `concept` is a declarative value in Origins. It usually corresponds to a physical representation in the graph. Most of the concepts map to concepts defined in the [PROV Data Model](http://www.w3.org/TR/prov-dm/).

<h3 id="model"><a href="#model">model</a></h3>

- Added: 0.9
- Context: Data Model

A model defines constraints and semantics to be applied to data. For example, a [component](#Component) must be [managed](#manages) by a [resource](#Resource) and have a unique [id](#id) relative to that resource.

<h3 id="uuid"><a href="#uuid">uuid</a></h3>

- Added: 0.9
- Context: Data Model

The identifier of an [occurrent](#Occurrent).

<h3 id="id"><a href="#id">id</a></h3>

- Added: 0.9
- Context: Data Model

The identifier of a [continuent](#Continuant). This is persisted across all [occurrents](#Occurrent) (revisions) of the continuent.

<h3 id="time"><a href="#time">time</a></h3>

- Added: 0.9
- Context: Data Model (internal)

The timestamp in milliseconds when an occurrent was processed by Origins.

<h3 id="properties"><a href="#properties">properties</a></h3>

- Added: 0.9
- Context: Data Model

Map of key/value pairs that represent the *content* of an occurrent.

<h3 id="sha1"><a href="#sha1">sha1</a></h3>

- Added: 0.9
- Context: Data Model (internal)

The SHA1 hex digest of the [properties](#properties) of an occurrent.

<h3 id="label"><a href="#label">label</a></h3>

- Added: 0.9
- Context: Data Model

The label of an [occurrent](#Occurrent). This is typically derived from the [properties](#properties), however this attribute is defined for consistency across occurrents for downstream consumption.

<h3 id="description"><a href="#description">description</a></h3>

- Added: 0.9
- Context: Data Model

The description of an [occurrent](#Occurrent). This is typically derived from the [properties](#properties), however this attribute is defined for consistency across occurrents for downstream consumption.

<h3 id="type"><a href="#type">type</a></h3>

- Added: 0.9
- Context: Data Model 

The type of an [occurrent](#Occurrent). This is typically derived from the [properties](#properties), however this attribute is defined for consistency across occurrents for downstream consumption.

<h3 id="resource"><a href="#resource">resource</a></h3>

- Added: 0.9
- Context: Loader

<h3 id="start"><a href="#start">start</a></h3>

- Added: 0.9
- Context: Loader

<h3 id="end"><a href="#end">end</a></h3>

- Added: 0.9
- Context: Loader

<h3 id="dependence"><a href="#dependence">dependence</a></h3>

- Added: 0.9
- Context: Data Model, Edge

<h3 id="direction"><a href="#direction">direction</a></h3>

- Added: 0.9
- Context: Data Model, Edge

<h3 id="manages"><a href="#manages">manages</a></h3>

- Added: 0.9
- Context: Graph (internal)

An edge in the graph between a [resource](#Resource) and [component](#Component) or [relationship](#Relationship). This relationship is used for scoping components and relationships to prevent [id](#id) collisions.
