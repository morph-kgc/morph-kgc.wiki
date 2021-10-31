<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

The supported data file formats are:
  - Tabular files: [CSV](https://en.wikipedia.org/wiki/Comma-separated_values), [TSV](https://en.wikipedia.org/wiki/Tab-separated_values), [Excel](https://www.microsoft.com/en-us/microsoft-365/excel), [Parquet](https://parquet.apache.org/documentation/latest/), [Feather](https://arrow.apache.org/docs/python/feather.html), [ORC](https://orc.apache.org/), [Stata](https://www.stata.com/), [SAS](https://www.sas.com), [SPSS](https://www.ibm.com/analytics/spss-statistics-software).
  - Hierarchical files: [JSON](https://www.json.org/json-en.html), [XML](https://www.w3.org/TR/xml/).

They accept the following **optional parameters**:


***


**`source_type`**

Indicates the tabular data format. It is **optional** since it can also be specified within the mapping files with _rml:referenceFormulation_ (e.g. _rml:referenceFormulation ql:PARQUET_ to use PARQUET). If it is provided it will **override** the reference formulation provided in the mapping files.

- Valid values: _CSV_, _TSV_, _EXCEL_, _PARQUET_, _FEATHER_, _ORC_, _STATA_, _SAS_, _SPSS_, _JSON_, _XML_
- Default value: 

**`file_path`**

Specifies the **local** path or **URL** of the data file. It is **optional** since it can be provided within the mapping file with _rml:source_. If it is provided it will **override** the local path or URL provided in the mapping files.

- Default value: 

***


CSV, TSV, XML and STATA support **compressed** files (gzip, bz2, zip, xz). Files are decompressed _on-the-fly_. Compression format is automatically inferred.