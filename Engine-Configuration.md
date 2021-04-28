<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

Morph-KGC execution can be tuned via the `CONFIGURATION` section in the **config file**. This section can be empty, in which case Morph-KGC will use the default parameters values. The options that can be provided in the `CONFIGURATION` section are:

## INPUT

**`na_filter`**

If specified, the values from the option `na_values` will be interpreted as _NULL_.

- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _yes_

**`na_values`**: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_

Set of values to be interpreted as _NULL_ when retrieving data from the input sources. The valid values are a list of values separated by commas.

- Default value: ,#N/A,N/A,#N/A N/A,n/a,NA,<NA>,#NA,NULL,null,NaN,nan

**`coerce_float`**

Attempts to convert values of non-string, non-numeric objects to floating point (e.g. _999.9999999999_ is read as _1000.0_). This applies only to input data sources that are relational databases. 
- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

**`delimiter`**

NOT IMPLEMENTED

**`encoding`**

NOT IMPLEMENTED

## OUTPUT

**`output_dir`**

Directory containing the output RDF files.
- Default value: `output`

**`output_file`**

File to write the results to. If it is empty (no value) then an independent output file is generated for each of the mapping partitions used.
- Default value: `result`

**`output_format`**

RDF serialization to use for output results.
- Valid values: _NTRIPLES_, _NQUADS_
- Default value: _NQUADS_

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

## MAPPINGS

**`mapping_partitions`**

Mapping partitioning criteria to use. Valid criterias are _S_ for subject, _P_ for predicate, _O_ for object and _G_ for graph. If no value is provided then no mapping partitions will be generated. If _GUESS_ is provided then Morph-KGC will infer which criterias can be applied to the mapping rules provided.
- Valid values: _GUESS_, empty (no value) or a string containing a subset of the following characters: _S_, _P_, _O_, _G_. E.g.: _PG_, _S_, _SPOG_
- Default value: _GUESS_

**`infer_sql_datatypes`**

- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _yes_

## MATERIALIZATION
**`chunksize`**

- Default value: 100000

## MULTIPROCESSING
**`number_of_processes`**

- Default value: _2 * number of CPUs in the system_

**`process_start_method`**

How to start new processes. This only applies if multiprocessing is enabled. Options are platform dependent, you can find more information [here](https://docs.python.org/3/library/multiprocessing.html#multiprocessing-start-methods).

- Valid values: _DEFAULT_, _SPAWN_, _FORK_, _FORKSERVER_
- Default value: _DEFAULT_

**`async`**

- Valid values: _yes_, _no_, _true_, _false_, _on_, _off_, _1_, _0_
- Default value: _no_

## LOGS
**`logging_level`**

Sets the level of the logging messages to show.
- Valid values: _DEBUG_, _INFO_, _WARNING_, _ERROR_, _CRITICAL_, _NOTSET_
- Default value: _INFO_

**`logs_file`**

- Default value: 