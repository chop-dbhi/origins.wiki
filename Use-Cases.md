#### Data Integration

Data integration is generally either preliminary work to incorporate data to perform some specific analysis or it's a large-scale data warehousing project. In either case the decisions made and general process are similar.

The resources involved typically include:

- Inclusion and exclusion criteria of data
    - e.g. "include people who live in new york", "prune items from the feed older than 5 minutes"
- The chosen sources data whether it be existing systems or prospective capture
    - e.g. census_data.csv, https://example.org/feed.json
    - The structure of these resources would represented as discrete components, e.g. column "name" vs. "age"
- The target data model/structure the data will be loaded into
    - e.g. "table 'person' in a PostgreSQL database"
- Code/process that performs the extract, transform and load (ETL) from the data sources into the target
    - Consists of queries, requests, mappings, aggregation, etc.
    - This process changes most often due to changes made to the above resources or due to technical constraints. In either case, knowing when, what, and why something changed increases the trustworthiness of the data.