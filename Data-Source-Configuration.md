<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

One entry in the config file for each data source. There is one parameters in each entry that is always **required**:

**`mappings`**

To specify the mapping file(s) for the data source. There are three options for this parameter:

- The path to one mapping file.
- The paths to multiple mapping files separated by commas.
- A directory containing all the mapping files for that data source.

In addition, each data source entry accepts the following **optional** parameter:

**`source_type`**

To indicate the data source format of the data source. If not provided ...

- Valid values: _RDB_, _CSV_, _TSV_, _PARQUET_, _FEATHER_, _ORC_, _STATA_, _SAS_, _SPSS_
