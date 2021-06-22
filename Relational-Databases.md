## Relational Databases

Relational databases use **`RDB`** for the `source_type` parameter. They requires one additional parameter:

**`db_url`**

It is a URL that configures the database engines (username, password, hostname, database name). See [here](https://docs.sqlalchemy.org/en/14/core/engines.html#database-urls) how to create datase URLs.

- Example: _dialect://username:password@host:port/database_

To use relational databases it is neccessary to **install the driver libraries**. We recommend the following ones:

- MySQL: [PyMySQL](https://pypi.org/project/PyMySQL/).
- PostgreSQL: [psycopg2](https://pypi.org/project/psycopg2/).
- Oracle: [cx-Oracle](https://pypi.org/project/cx-Oracle/).
- Microsoft SQL Server: [pyodbc](https://pypi.org/project/pyodbc/).
- MariaDB: [PyMySQL](https://pypi.org/project/PyMySQL/).
- SQLite: does not need additional libraries.

Morph-KGC is **case sensitive** regarding **SQL identifiers**. This means that column and table names in the mappings must be the same than in the database (no matter if the mapping uses [delimited SQL identifiers](https://www.w3.org/2001/sw/rdb2rdf/r2rml/#dfn-sql-identifier)). This is because Morph-KGC uses enclosing characters for identifiers in the queries to avoid problems with reserved words.