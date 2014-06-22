Origins defines a uniform API for extracting structural and descriptive metadata from data-based resources such as relational databases, document stores, web services, and structured text files. It removes the need to know how PostgreSQL stores it's schema information, how REDCap data dictionaries are structured, and how to get all the fields and their occurrences across documents in a MongoDB collection.

## Example

*This example uses a test SQLite database that is included in this repository. If you used Pip to install Origins, just clone or [download](https://github.com/cbmi/origins/archive/master.zip) the repository to work with the examples.*

```python
>>> import origins
>>> db = origins.connect('sqlite', path='./tests/data/chinook.sqlite')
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
>>> db.tables['Employee'].columns['Title'].props
{'default_value': None,
 'index': 3,
 'name': 'Title',
 'nullable': True,
 'primary_key': 0,
 'type': 'NVARCHAR(30)'}
```

For a more thorough example, walk through the [Origins Introduction example](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Origins%2520Introduction.ipynb) and check out the [many other examples](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/) using the other backends.

## Install

Supports Python 2.7, 3.2, 3.3, 3.4

```bash
pip install origins
```

A base Origins install supports the following backends:

- delimited (csv, tab)
- datadict
- directory
- sqlite
- redcap-csv

The other backends require additional libraries (usually one) in order to connect to the data source. View the list of [[built-in backends|Resource Backends#builtin-backends]] for the install requirements.

## Use Cases

- General information purposes
    - Registry of resources for a project, team, organization, etc.
    - Cross-organization collaboration
    - Annotate with high-level transformations required to move data out of systems
- Data provenance
    - Includes lineage of data
    - Invalidation of references
        - If A references B and B changes, the reference to B may no longer be valid
- Definition of logical resources for ETL workflows
    - *Shopping cart* of elements across resources that may be required or useful for a project
- "Common Data Elements"
    - Logical resource containing the canonical elements that other physical elements map to across resources
- Normalized data access layer
    - Metadata can be used to generate queries, statements, expressions, web requests, etc. for fetching the underlying data
    - As with any programmatic access layer (e.g. an ORM), the data model needs to be expressed somewhere that can be mapped to the underlying system's interface, i.e. a language (SQL), API or protocol