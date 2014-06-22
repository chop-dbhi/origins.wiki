A **resource backend** is composed of a *client* and a set of classes for each structural component in the metadata, such as *database*, *table*, and *column* (for relationship databases). The client does all the *heavy lifting* of connecting to the resource and extracting the metadata.

- [Relational Databases](#relational-databases)
- [Document Stores](#document-stores)
- [Delimited Files](#delimited-files)
- [Data Dictionaries](#data-dictionaries)
- [Excel](#excel)
- [File System](#file-system)
- [Variant Call Format (VCF) Files](#variant-call-format-vcf-files)
- [REDCap (MySQL)](#redcap-mysql)
- [REDCap (REST API)](#redcap-rest-api)
- [REDCap (CSV)](#redcap-csv)
- [Harvest (REST API)](#harvest-rest-api)

### Built-in Backends

Backends are grouped by type. The first section lists the backend name and any dependencies that must be installed for the backend.

One or more *options* can be passed to the backend. The backend *hierarchy* lists the path from the origin to the components, for example `db.tables` will access the tables and `db.tables['Employee'].columns` will access all the columns on the `Employee` table.

#### Relational Databases

- [`sqlite`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Origins%2520Introduction.ipynb)
- [`postgresql`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/PostgreSQL%2520Example.ipynb) - requires [psycopg2](https://pypi.python.org/pypi/psycopg2)
- [`mysql`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/MySQL%2520Example.ipynb) - requires [PyMySQL](https://pypi.python.org/pypi/PyMySQL) or [MySQL-python](https://pypi.python.org/pypi/MySQL-python)
- [`oracle`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Oracle%2520Example.ipynb) - requires [cx_Oracle](https://pypi.python.org/pypi/cx_Oracle)

**Options**

- `database` - name of the database
- `host` - host of the server
- `port` - port of the server
- `user` - user for authentication
- `password` - password for authentication

**Hierarchy**

- `database`
- `schemas` (PostgreSQL only)*
- `tables`
- `columns`

*Note: In addition to the PostgreSQL backend supporting schemas, it also provides direct access to the tables under the `public` schema via the `tables` property.*

#### Document Stores

- [`mongodb`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/MongoDB%2520Example.ipynb) - requires [PyMongo](https://pypi.python.org/pypi/pymongo)

**Options**

- `database` - name of the database
- `host` - host of the server
- `port` - port of the server
- `user` - user for authentication
- `password` - password for authentication

**Hierarchy**

- `database`
- `collections`
- `fields`*

*Note: the fields of nested documents are not included.*

#### Delimited Files

Backends for fixed width delimited files.

- [`delimited`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Delimited%2520Example.ipynb)
- `csv` - Alias to the `delimited` backend with a `,` (comma) delimiter
- `tab` - Alias to the `delimited` backend with a `\t` (tab) delimiter

**Options**

- `path` - Path to the file
- `delimiter` - The delimiter between fields, defaults to comma
- `header` - A list/tuple of column names. If not specified, the header will be detected if it exists, otherwise the column names will be the indices.
- `sniff` - The number of bytes to use of the file when detecting the header.
- `dialect` - `csv.Dialect` instance. This will be detected if not specified.

**Hierarchy**

- `file`
- `columns`

### Data Dictionaries

Backends for data dictionary-style delimited files.

- [`datadict`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/DataDict%2520Example.ipynb)

**Options**

- `path` - Path to the file
- `delimiter` - The delimiter between fields, defaults to comma
- `header` - A list/tuple of column names. If not specified, the header will be detected if it exists, otherwise the field names will be the indices.
- `sniff` - The number of bytes to use of the file when detecting the header.
- `dialect` - `csv.Dialect` instance. This will be detected if not specified.

**Hierarchy**

- `file`
- `fields`

#### Excel

- [`excel`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Excel%2520Example.ipynb) - requires [openpyxl](https://pypi.python.org/pypi/openpyxl)

**Options**

- `path` - Path to the file
- `headers` - If `True`, the first row on each sheet will be assume to be the header. If `False` the column indices will be used. If a list/tuple, the columns will apply to the first sheet. If a dict, keys are the sheet names and the values are a list/tuple of column names for the sheet.

**Hierarchy**

- `workbook`
- `sheets`
- `columns`

_Note: Sheets are assumed to be fixed width based on the first row._

#### File System

Backends for interacting with files and directories.

- [`directory`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Directory%2520Example.ipynb)

**Options**

- `path` - Path to directory
- `recurse` - If true, directories will be recursed, Default is true.
- `depth` - If `recurse` is true, this defines the maximum depth of recursion. Default is None (no maximum depth).
- `pattern` - Glob-style pattern for matching files. Default '*' (everything)
- `hidden` - If true, hidden files will be matched as well. Default is false.

**Hierarchy**

- `directory`
- `files`

#### Variant Call Format (VCF) Files

- [`vcf`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/VCF%2520Example.ipynb) - requires [PyVCF](https://pypi.python.org/pypi/PyVCF)

**Options**

- `path` - Path to VCF file

**Hierarchy**

- `file`
- `field`

#### REDCap (MySQL)

- [`redcap-mysql`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/REDCap%2520MySQL%2520Example.ipynb) - depends on MySQL backend

**Options**

- `project` - name of the project to access
- `database` - name of the database (defaults to 'redcap')
- `host` - host of the server
- `port` - port of the server
- `user` - user for authentication
- `password` - password for authentication

**Hierarchy**

- `project`
- `forms`
- `fields`

#### REDCap (REST API)

- [`redcap-api`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/REDCap%2520API%2520Example.ipynb) - depends on [PyCap](https://pypi.python.org/pypi/PyCap)

**Options**

- `url` - REDCap API URL
- `token` - REDCap API token for the project
- `name` - Name of the project being accessed (this is merely an identifier). _Note, this is required since PyCap does not currently export the name of the project itself through it's APIs._

**Hierarchy**

- `project`
- `forms`
- `fields`

#### REDCap (CSV)

- [`redcap-csv`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/REDCap%2520CSV%2520Example.ipynb)

**Options**

- `path` - Path to the REDCap data dictionary CSV file

**Hierarchy**

- `project`
- `forms`
- `fields`

#### Harvest (REST API)

- [`harvest`](http://nbviewer.ipython.org/urls/raw.github.com/cbmi/origins/master/notebooks/Harvest%2520Example.ipynb) - depends on [requests](https://pypi.python.org/pypi/requests)

**Options**

- `url` - Harvest API URL
- `token` - Harvest API token if authentication is required

**Hierarchy**

- `application`
- `categories`
- `concepts`
- `fields`