<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

One section in the configuration file for each data source. There is one parameter in the section that is always **required**:


***


**`mappings`**

To specify the mapping file(s) for the data source. There are three options for this parameter:

- The path to one mapping file.
- The paths to multiple mapping files separated by commas.
- A directory containing all the mapping files for that data source.


***

Morph-KGC is **case sensitive** regarding **SQL identifiers**. This means that column, table and reference names in the mappings must be the same than in the data sources (no matter if the mapping uses [delimited SQL identifiers](https://www.w3.org/2001/sw/rdb2rdf/r2rml/#dfn-sql-identifier)). This is because Morph-KGC uses enclosing characters for identifiers in the queries to avoid problems with reserved words.