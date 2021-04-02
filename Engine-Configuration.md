Morph-KGC execution can be tuned via the `CONFIGURATION` section in the config file. This section can be empty and Morph-KGC will use the default parameters values. The options that can be provided in the `CONFIGURATION` section are:

## INPUT

**`na_values`**

- Default value: 

**`coerce_float`**

- Default value: 

## OUTPUT

**`output_dir`**

- Default value: 

**`output_file`**

- Default value: 

**`output_format`**

- Default value: 

RDF serialization to use for output results.
- Valid values: _NTRIPLES_, _NQUADS_
- Default value: _NQUADS_

**`clean_output_dir`**

- Default value: 

**`only_printable_characters`**

- Default value: 

## MAPPINGS

**`mapping_partitions`**

Mapping partitioning criteria to use. Valid criterias are _S_ for subject, _P_ for predicate, _O_ for object and _G_ for graph. If no value is provided then no mapping partitions will be generated. If _GUESS_ is provided then Morph-KGC will infer which criterias can be applied to the mapping rules provided.
- Valid values: _GUESS_, empty (no value) or a string containing a subset of the following characters: _S_, _P_, _O_, _G_. E.g.: _PG_, _S_, _SPOG_
- Default value: _GUESS_

**`infer_sql_datatypes`**

- Default value: 

## MATERIALIZATION
**`chunksize`**

- Default value: 

## MULTIPROCESSING
**`number_of_processes`**

- Default value: _2 * number of CPUs in the system_

**`process_start_method`**

How to start new processes. This is only applies if multiprocessing is enabled. Options are platform dependent, you can find more information [here](https://docs.python.org/3/library/multiprocessing.html#multiprocessing-start-methods).

- Valid values: _DEFAULT_, _SPAWN_, _FORK_, _FORKSERVER_
- Default value: _DEFAULT_

**`async`**

- Default value: 

## LOGS
**`logging_level`**

Sets the level of the logging messages to show.
- Valid values: _DEBUG_, _INFO_, _WARNING_, _ERROR_, _CRITICAL_, _NOTSET_
- Default value: _INFO_

**`logs_file`**

- Default value: 