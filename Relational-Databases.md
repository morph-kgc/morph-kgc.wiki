<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

Relational databases use **`RDB`** for the `source_type` parameter. The supported engines are [MySQL](https://www.mysql.com/), [PostgreSQL](https://www.postgresql.org/), [Oracle](https://www.oracle.com/database/), [Microsoft SQL Server](https://www.microsoft.com/sql-server), [MariaDB](https://mariadb.org/), [SQLite](https://www.sqlite.org/index.html). The additional parameters required are:


***


**`db_url`**

It is a URL that configures the database engine (username, password, hostname, database name). See [here](https://docs.sqlalchemy.org/en/14/core/engines.html#database-urls) how to create the datase URLs.

- Example: _dialect+driver://username:password@host:port/database_

**`source_type`**

To indicate that the data source is a relational database. It is **optional**, since by providing `db_url` Morph-KGC already assumes the data source type is _RDB_.

- Valid value: _RDB_


***


To use relational databases it is neccessary to first **install the DBAPI driver**. We recommend the following ones:

- MySQL: [PyMySQL](https://pypi.org/project/PyMySQL/).
- PostgreSQL: [psycopg2](https://pypi.org/project/psycopg2/).
- Oracle: [cx-Oracle](https://pypi.org/project/cx-Oracle/).
- Microsoft SQL Server: [pyodbc](https://pypi.org/project/pyodbc/).
- MariaDB: [PyMySQL](https://pypi.org/project/PyMySQL/).
- SQLite: does not need any additional DBAPI driver.

Morph-KGC relies on [SQLAlchemy](https://www.sqlalchemy.org/). Many DBAPI drivers are supported, you can check the full list [here](https://docs.sqlalchemy.org/en/14/dialects/index.html#included-dialects).

Morph-KGC is **case sensitive** regarding **SQL identifiers**. This means that column and table names in the mappings must be the same than in the database (no matter if the mapping uses [delimited SQL identifiers](https://www.w3.org/2001/sw/rdb2rdf/r2rml/#dfn-sql-identifier)). This is because Morph-KGC uses enclosing characters for identifiers in the queries to avoid problems with reserved words.