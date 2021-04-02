Morph-KGC execution can be tuned via the `CONFIGURATION` section in the config file. This section can be empty and Morph-KGC will use the default parameters values. The options that can be provided in the `CONFIGURATION` section are:

## INPUT

**`na_values`**

**`coerce_float`**

## OUTPUT

**`output_dir`**

**`output_file`**

**`output_format`**

**`clean_output_dir`**

**`only_printable_characters`**

## MAPPINGS

**`mapping_partitions`**

**`infer_sql_datatypes`**

## MATERIALIZATION
**`chunksize`**

## MULTIPROCESSING
**`number_of_processes`**

- Default value: _2 * number of CPUs in the system_

**`process_start_method`**

How to start new processes. This is only applies if multiprocessing is enabled. Options are platform dependent, you can find more information [here](https://docs.python.org/3/library/multiprocessing.html#multiprocessing-start-methods).

- Valid values: _DEFAULT_, _SPAWN_, _FORK_, _FORKSERVER_
- Default value: _DEFAULT_

**`async`**

## LOGS
**`logging_level`**

Sets the level of the logging messages to show.
- Valid values: _DEBUG_, _INFO_, _WARNING_, _ERROR_, _CRITICAL_, _NOTSET_
- Default value: _INFO_

**`logs_file`**