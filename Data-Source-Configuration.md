<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

One entry in the config file for each data source. Depending on the data source, different parameters are required. The `mappings` parameter is the only one that is always needed.

# Relational Databases
[Database URLs](https://docs.sqlalchemy.org/en/14/core/engines.html#database-urls)

Morph-KGC is **case sensitive** regarding SQL identifiers. This means that column and table names in the mappings must be the same than in the database (no matter if the mapping uses [delimited SQL identifiers](https://www.w3.org/2001/sw/rdb2rdf/r2rml/#dfn-sql-identifier)). This is because Morph-KGC uses enclosing characters for identifiers in the queries to avoid problems with reserved words.

# Tabular

## CSV & TSV

- It supports local files or file **URLs**.
- It also supports **compressed** files. Decompression is done __on-the-fly__. Compression format is automatically inferred.

