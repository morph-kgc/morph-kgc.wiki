The configuration of Morph-KGC is via a config file. This file is divided in sections. The possible sections are:

**`DEFAULT`**

Specifies variables that can be used in all other sections for convenience. For instance, you can set `_mappings_dir: ../testing/mappings_` so that `_mapping_dir_` can be used in the rest of sections.

This section 

**`CONFIGURATION`**

Contains the parameters to tune the execution of Morph-KGC. The complete list of parameters can he found [here](https://github.com/oeg-upm/Morph-KGC/wiki/Engine-Configuration).

**One section for each `DATA SOURCE`**

Each input data source has its own section. This section must provide at least the path to the mapping files. Depending on the data format different parameters will be required. A complete guide for each accepted data format can be found [here](https://github.com/oeg-upm/Morph-KGC/wiki/Data-Source-Configuration).

