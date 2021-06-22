<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

One entry in the config file for each data source. There are two parameters in each entry that are always requiered:

**`mappings`**

To specify the mapping file(s) for the data source. There are three options for this parameter:

- The path to one mapping file.
- The paths to multiple mapping files separated by commas.
- A directory containing all the mapping files for that data source.

**`source_type`**

To indicate the data source format of the data source.

- Valid values: `RDB`, `CSV`, `TSV`, `PARQUET`, `FEATHER`, `ORC`, `STATA`, `SAS`, `SPSS`.

Next you can find specific information for each **`source_type`**.

## RDB

This source type corresponds to **relational databases**. The supported engines are [MySQL](https://www.mysql.com/), [PostgreSQL](https://www.postgresql.org/), [Oracle](https://www.oracle.com/database/), [Microsoft SQL Server](https://www.microsoft.com/sql-server), [MariaDB](https://mariadb.org/), [SQLite](https://www.sqlite.org/index.html). It requires one additional parameter:

**`db_url`**

It is a URL that configures the database engines (username, password, hostname, database name). See [here](https://docs.sqlalchemy.org/en/14/core/engines.html#database-urls) how to create datase URLs.

- Example: *dialect://username:password@host:port/database*

To use relational databases it is neccessary to install the corresponding driver libraries. We recommend the following ones:

- MySQL: [PyMySQL](https://pypi.org/project/PyMySQL/).
- PostgreSQL: [psycopg2](https://pypi.org/project/psycopg2/).
- Oracle: [cx-Oracle](https://pypi.org/project/cx-Oracle/).
- Microsoft SQL Server: [pyodbc](https://pypi.org/project/pyodbc/).
- MariaDB: [PyMySQL](https://pypi.org/project/PyMySQL/).
- SQLite: does not need additional libraries.

Morph-KGC is **case sensitive** regarding SQL identifiers. This means that column and table names in the mappings must be the same than in the database (no matter if the mapping uses [delimited SQL identifiers](https://www.w3.org/2001/sw/rdb2rdf/r2rml/#dfn-sql-identifier)). This is because Morph-KGC uses enclosing characters for identifiers in the queries to avoid problems with reserved words.

## CSV & TSV

- It supports local files or file **URLs**.
- It also supports **compressed** files. Decompression is done *on-the-fly*. Compression format is automatically inferred.

