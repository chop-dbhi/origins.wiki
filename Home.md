## Overview

Origins is a toolkit for **modeling**, **organizing**, and **tracking** domain knowledge.

Modeling domain knowledge involves:

- identifying components relevant to the application
- defining relationships between components understood by the domain
- declaring dependence in relationships for automatic change propagation

Organizing domain knowledge involves:

- combining components and relationships into resources for application context
- grouping resources into one or more collections for organization and discoverability

Tracking domain knowledge involves:

- accounting for whom or what influence the components and relationships
- maintaining a change history for each component or relationship
- assessing dependents of changed components

## Layers

### Data Model

The Origins data model is a superset of the [W3C PROV data model](http://www.w3.org/TR/prov-dm/) which provides structure for representing provenance data. The data model defines component and relationship types that are sub-types of the PROV Entity type as well as organizational types including resource and collection.

### Graph Database

The data model is expressed as a graph to facilitate the flexibility of the domain and target applications. Data is persisted to [Neo4j](http://www.neo4j.org), a highly scalable and ACID compliant graph database.

### Programmatic API

Origins comes with a set of tailored Cypher queries and programmatic API for effectively utilizing the data model. Common operations include *retrieving all revisions of a component*, *retrieving all sources of a component*, or *finding the most connected component*.

### REST Service

To increase the number of possible consumers of the graph, Origins comes with a REST(ful) service that exposes resources corresponding to most of the functions defined in programmatic API. Response data are tailored to kind of operation being performed (GET, PUT, POST) and make effective use of data linking.

### Web Client

To start making use of Origins immediately, a web client is provided that consists only of static files for ease of deployment. The client consumes the REST service supplied by Origins and targets information and administration needs of the data.

## Terminology

- **Source** - A system, service, or file that exposes metadata which can be derived into resources.
- **Generator** - A service that reads, parses, or communicates with one or sources that produces resources.
- **Publisher** - A service that exposes resources that are pre-defined or generated on-the-fly.
- **Host** - An Origins service that consumes resources
- **Topology** - The interconnected network of hosts that are connected based on linked components