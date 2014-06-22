Origins graph API uses [Neo4j](http://www.neo4j.org) for storing resources as native graphs.

### What is a *resource*?

A resource is composed of components and relationships. Let's walk through an example.

```python
>>> import origins

# Connect to a SQLite database. This object can be considered the *top-level*
# component, i.e. the root of the tree.
>>> db = origins.connect('sqlite', path='./tests/data/chinook.sqlite')

# A relational database has tables which are also components
>>> db.tables
(Table('Album'),
 Table('Artist'),
 Table('Customer'),
 Table('Employee'),
 Table('Genre'),
 Table('Invoice'),
 Table('InvoiceLine'),
 Table('MediaType'),
 Table('Playlist'),
 Table('PlaylistTrack'),
 Table('Track'))

# And finally, tables have columns which are components
>>> db.tables['Employee'].columns
(Column('EmployeeId'),
 Column('LastName'),
 Column('FirstName'),
 Column('Title'),
 Column('ReportsTo'),
 Column('BirthDate'),
 Column('HireDate'),
 Column('Address'),
 Column('City'),
 Column('State'),
 Column('Country'),
 Column('PostalCode'),
 Column('Phone'),
 Column('Fax'),
 Column('Email'))
```

*Relationships* provide structure between components. Calling the `rels()` method on a component will show the relationships to other components.

```python
>>> db.rels()
(Rel(Database('chinook.sqlite')-DEFINES->Table('Artist')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Invoice')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Playlist')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('MediaType')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Genre')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Album')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Customer')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('InvoiceLine')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Track')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('Employee')),
 Rel(Database('chinook.sqlite')-DEFINES->Table('PlaylistTrack')))
```

Collectively, components and relationships make up a resource representing the `chinook.sqlite` database.

*For the purposes of this article, one can assume a one-to-one relationship between a connected backend and a resource.*

### Resource as a graph

It is quite obvious that an Origins component and relationship are very similar to a general node and edge in graph terminology. This is not a coincidence since the internal data structures used by Origins are graphs. This makes it very easy to export as generic graph structures and load into a graph database.

Origins has built-in APIs for manipulating resources in Neo4j. Using the example above, we can export the database into an intermediate data structure.

```python
# Give the exported resource a name
>>> data = db.export('chinook.sqlite')
>>> list(data.keys())
['version', 'resource', 'components', 'relationships']
```

The `resource` entry defines the name and/or properties of the resource, which has been defined as `chinook.sqlite`. If an explicit name is not provided, it will be derived from the top-level component being exported. In many cases this should be suitable, but for resources that are file-based, it's very common that the derived resource name will also differ. This will become relevant down below.

`components` and `relationships` are maps of an identifier to a set of attributes such as the label, type, and properties of the component itself. Components and relationships must be uniquely identified in a resource.

`version` is the version number of the file format to prevent backwards compatibility issues if the format changes in the future.

This intermediate data structure was developed to decouple the connect API from the graph API. This enables third-party libraries to produce a compatible format and still load it into the graph. Furthermore, the format is JSON-compatible which simplifies the exchange of the data.

A resource graph can be created by using the `graph.sync` function:

```python
>>> origins.graph.sync(data)
```

Why is it called `sync`? For active resources, components and relationships change often. For example, a relational database table may be further normalized, which results in new tables and columns and removing previous existing ones. It is called `sync` because for each subsequent export, only the difference (diff) between the export and the current state of the graph will be merged into the graph.

This comes back to the need for a stable resource name. If a different resource name was defined in the exported data, subsequent syncs would create *new* resources rather than target the existing one.