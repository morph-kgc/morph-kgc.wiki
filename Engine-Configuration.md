<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

Morph-KGC execution can be tuned via the **`CONFIGURATION`** section in the **configuration file**. This section can be empty, in which case Morph-KGC will use the default parameters values. The options that can be provided in the **`CONFIGURATION`** section are:

## INPUT
**`na_filter`**

If specified, the values from the option `na_values` will be interpreted as _NULL_.
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _yes_

**`na_values`**

Set of values to be interpreted as _NULL_ when retrieving data from the input sources. The valid values are a list of values separated by commas.

- Default value: ,_#N/A_,_N/A_,_#N/A N/A_,_n/a_,_NA_,_\<NA\>_,_#NA_,_NULL_,_null_,_NaN_,_nan_,_None_

***

## OUTPUT
**`output_dir`**

Directory containing the output RDF files.
- Default value: _output_

**`output_file`**

File to write the results to. If it is empty (no value) then an independent output file is generated for each group of the mapping partition.
- Default value: _result_

**`output_format`**

RDF serialization to use for output results.
- Valid values: _N-TRIPLES_, _N-QUADS_
- Default value: _N-QUADS_

**`clean_output_dir`**

Remove everything from *output_dir* before starting with materialization.
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

**`only_printable_characters`**

Remove characters in the genarated RDF that are not printable.
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

**`safe_percent_encoding`**

Set of ASCII characters that should not be percent encoded. The valid values are a list of values separated by commas (e.g. _:,/,+_). All characters are encoded by default. This functionality is provided by [urllib](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.quote).

- Default value:

***

## MAPPINGS
**`mapping_partition`**

Mapping partitioning algorithm to use. Mapping partitioning can also be disabled.
- Valid values: _PARTIAL-AGGREGATIONS_, _MAXIMAL_, _no_, _false_, _off_, _0_
- Default value: _PARTIAL-AGGREGATIONS_

**`infer_sql_datatypes`**

Infer datatypes for relational databases. If a literal already has a datatype in the mapping, then the datatype will not be inferred. 
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

***

## MATERIALIZATION
**`chunksize`**

Size of the chunks in which data is processed. Chunk processing is not supported for PARQUET, FEATHER, ORC and SPSS formats, for which chunksize will be ignored.
- Default value: _100000_

***

## MULTIPROCESSING
**`number_of_processes`**

The number of processes to use. If _1_, multiprocessing is disabled.
- Default value: _2 * number of CPUs in the system_

***

## LOGS
**`logging_level`**

Sets the level of the log messages to show.
- Valid values: _DEBUG_, _INFO_, _WARNING_, _ERROR_, _CRITICAL_, _NOTSET_
- Default value: _INFO_

**`logging_file`**

If not provided, log messages will be redirected to stdout. If a file path is provided, log messages will be written to file.
- Default value: 

***

## ORACLE
To run Morph-KGC with Oracle, the libraries of the [Oracle Client](https://www.oracle.com/database/technologies/instant-client/downloads.html) need to be loaded. See [cx_Oracle Installation](https://cx-oracle.readthedocs.io/en/latest/user_guide/installation.html) to install these libraries. See [cx_Oracle Initialization](https://cx-oracle.readthedocs.io/en/latest/user_guide/initialization.html) to setup the initialization of Oracle. Depending on the selected option, provide the following parameters in Morph-KGC accordingly:

***

**`oracle_client_lib_dir`**

*lib_dir* directory specified in a call to *[cx_Oracle.init_oracle_client()](https://cx-oracle.readthedocs.io/en/latest/api_manual/module.html#cx_Oracle.init_oracle_client)*.
- Default value: 


**`oracle_client_config_dir`**

*config_dir* directory specified in a call to *[cx_Oracle.init_oracle_client()](https://cx-oracle.readthedocs.io/en/latest/api_manual/module.html#cx_Oracle.init_oracle_client)*.
- Default value: 

***