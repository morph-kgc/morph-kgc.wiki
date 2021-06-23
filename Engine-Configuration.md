<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

Morph-KGC execution can be tuned via the **`CONFIGURATION`** section in the **config file**. This section can be empty, in which case Morph-KGC will use the default parameters values. The options that can be provided in the **`CONFIGURATION`** section are:

## INPUT
**`na_filter`**
If specified, the values from the option `na_values` will be interpreted as _NULL_.
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _yes_

**`na_values`**: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
Set of values to be interpreted as _NULL_ when retrieving data from the input sources. The valid values are a list of values separated by commas.

- Default value: ,_#N/A_,_N/A_,_#N/A N/A_,_n/a_,_NA_,_<NA>_,_#NA_,_NULL_,null_,_NaN_,_nan_

**`coerce_float`**
Attempts to convert values of non-string, non-numeric objects to floating point (e.g. _999.9999999999_ is read as _1000.0_). This applies only to **RDB** data sources. 
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

***

## OUTPUT
**`output_dir`**
Directory containing the output RDF files.
- Default value: _output_

**`output_file`**
File to write the results to. If it is empty (no value) then an independent output file is generated for each of the mapping partitions used.
- Default value: _result_

**`output_format`**
RDF serialization to use for output results.
- Valid values: _N-TRIPLES_, _N-QUADS_
- Default value: _N-QUADS_

**`clean_output_dir`**
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _yes_

**`only_printable_characters`**
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

**`materialize_default_graph`**
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

**`output_method`**
NOT IMPLEMENTED. By graph, by data source, all in one file, by mapping partition, by RDF class

***

## MAPPINGS
**`mapping_partitions`**
Mapping partitioning algorithm to use. Mapping partitioning can also be disabled.
- Valid values: _PARTIAL-AGGREGATIONS_, _MAXIMAL_, _no_, _false_, _off_, _0_
- Default value: _PARTIAL-AGGREGATIONS_

**`infer_sql_datatypes`**
Whether to infer datatypes for relational databases. If a literal already has a datatype in the mapping, then the datatype will not be inferred. 
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _yes_

***

## MATERIALIZATION
**`chunksize`**
Size of the chunks in which data is processed. Chunk processing is not supported for PARQUET, FEATHER, ORC and SPSS formats, for which chunksize will be ignored.
- Default value: _100000_

***

## MULTIPROCESSING
**`number_of_processes`**
The number of processes to use. If _1_, multiprocessing is not used. 
- Default value: _2 * number of CPUs in the system_

**`process_start_method`**
How to start new processes. This only applies if multiprocessing is enabled. Options are platform dependent, you can find more information [here](https://docs.python.org/3/library/multiprocessing.html#multiprocessing-start-methods).

- Valid values: _DEFAULT_, _SPAWN_, _FORK_, _FORKSERVER_
- Default value: _DEFAULT_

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
