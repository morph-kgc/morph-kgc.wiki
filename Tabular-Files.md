<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

The tabular formats are [CSV](https://en.wikipedia.org/wiki/Comma-separated_values), [TSV](https://en.wikipedia.org/wiki/Tab-separated_values), [Parquet](https://parquet.apache.org/documentation/latest/), [Feather](https://arrow.apache.org/docs/python/feather.html), [ORC](https://orc.apache.org/), [Stata](https://www.stata.com/), [SAS](https://www.sas.com), [SPSS](https://www.ibm.com/analytics/spss-statistics-software). Their respective `source_type` parameter values are **`CSV`**, **`TSV`**, **`PARQUET`**, **`FEATHER`**, **`ORC`**, **`STATA`**, **`SAS`**, **`SPSS`**. The accept an optional parameter:

**`file_path`**

Specifies the local path or URL of the data file. It is **optional** since it can be provided within the mapping file. If it is provided it will override the local path or URL provided in the mapping files.

A **local** file path or a **URL** are valid.

CSV & TSV support compressed files. Files are decompressed _on-the-fly_. Compression format is automatically inferred.