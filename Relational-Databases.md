<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

The supported DBMSs are [MySQL](https://www.mysql.com/), [PostgreSQL](https://www.postgresql.org/), [Oracle](https://www.oracle.com/database/), [Microsoft SQL Server](https://www.microsoft.com/sql-server), [MariaDB](https://mariadb.org/), [SQLite](https://www.sqlite.org/index.html). To use relational databases it is neccessary to first **install the DBAPI driver**. We recommend the following ones:

- MySQL: [PyMySQL](https://pypi.org/project/PyMySQL/).
- PostgreSQL: [psycopg2](https://pypi.org/project/psycopg2/).
- Oracle: [cx-Oracle](https://pypi.org/project/cx-Oracle/).
- Microsoft SQL Server: [pyodbc](https://pypi.org/project/pyodbc/).
- MariaDB: [PyMySQL](https://pypi.org/project/PyMySQL/).
- SQLite: does not need any additional DBAPI driver.

Morph-KGC relies on [SQLAlchemy](https://www.sqlalchemy.org/). Many DBAPI drivers are supported, you can check the full list [here](https://docs.sqlalchemy.org/en/14/dialects/index.html#included-dialects).

The additional **parameters required** are:


***


**`db_url`**

It is a URL that configures the database engine (username, password, hostname, database name). See [here](https://docs.sqlalchemy.org/en/14/core/engines.html#database-urls) how to create the datase URLs.

- Example: _dialect+driver://username:password@host:port/database_

**`source_type`**

To indicate that the data source is a relational database. It is **optional**, since by providing `db_url` Morph-KGC already assumes the data source type is _RDB_.

- Valid value: _RDB_

***

## ORACLE
To use Morph-KGC with [Oracle](https://www.oracle.com/database/) you may need some additional parameters depending on your operating system. See [cx_Oracle Installation](https://cx-oracle.readthedocs.io/en/latest/user_guide/installation.html) to see how to install the DBMS properly. Depending on the installation option selected you may need to provide addiditional parameters in Morph-KGC to configura the [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client.html):

***

**`oracle_client_lib_dir`**

This corresponds to the parameter *lib_dir* of function *[init_oracle_client](https://cx-oracle.readthedocs.io/en/latest/api_manual/module.html#cx_Oracle.init_oracle_client)*. 

**`oracle_client_config_dir`**

This corresponds to the parameter *config_dir* of function *[init_oracle_client](https://cx-oracle.readthedocs.io/en/latest/api_manual/module.html#cx_Oracle.init_oracle_client)*. 

***