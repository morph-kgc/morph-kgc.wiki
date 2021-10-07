<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

The configuration of Morph-KGC is done via a configuration file. This file is divided in sections. The possible sections are:

***

**`CONFIGURATION`**

- Contains the parameters that tune the execution of Morph-KGC. The full list of parameters can he found [here](https://github.com/oeg-upm/Morph-KGC/wiki/Engine-Configuration).

**One section for each `DATA SOURCE`**

- Each input data source has its own section. This section must provide at least the path to the mapping files. Depending on the data format different parameters will be required. A complete guide for each accepted data format can be found [here](https://github.com/oeg-upm/Morph-KGC/wiki/Data-Source-Configuration).

**`DEFAULT`**

- It is **optional** and it can be used to specify variables that can be used in all other sections for  convenience.\
For instance, you can set _mappings_dir: ../testing/mappings_ so that _mapping_dir_ can be used in the rest of sections.

***

### Example configuration file

Below is an example configuration file with one input relational source. In this case `DataSource1` is the only data source section, but additional data sources can be considered by including more sections. [Here](https://github.com/oeg-upm/Morph-KGC/tree/main/examples) you can find additional configuration files examples that are more complete.

```
[DEFAULT]
main_dir: ../testing
mappings_dir: ../testing/mappings

[CONFIGURATION]

output_dir=${main_dir}/output
output_file=result

[DataSource1]
source_type=RDB
mappings=${mappings_dir}/mapping_file.rml.ttl
db_url=mysql+pymysql://root:root@localhost:3306/db_name
```

