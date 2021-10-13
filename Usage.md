In the following we provide different ways to run Morph-KGC. Installation is explained in [getting started](https://github.com/oeg-upm/Morph-KGC/wiki/Getting-Started). How to generate the configuration file is covered [here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration).

## Command line

This is the best option in most use cases. It allows to use the entire power of Morph-KGC.

To run the engine using the command line you just need to execute the following:
```
python3 -m morph_kgc path/to/configuration.ini
```

## Library

Morph-KGC can be run as a library to generate an [RDFlib](https://rdflib.readthedocs.io/en/stable/) graph. To generate the RDF and load it in an RDFlib graph you just need to call `materialize` and provide the path to the configuration file as argument.

```python
import morph_kgc

# generate the triples and load them to an RDFlib graph
graph = morph_kgc.materialize('/path/to/configuration.ini')

# work with the graph
graph.query(' SELECT DISTINCT ?classes WHERE { ?s a ?classes } ')
graph.serialize(destination='result.ttl', format='turtle')
```

`materialize` also accepts the configuration file directly as a string:

```python
import morph_kgc

# configuration file
config = """
            [DataSource1]
            source_type=RDB
            mappings=/path/to/mapping/mapping_file.rml.ttl
            db_url=mysql+pymysql://user:password@localhost:3306/db_name
         """

# generate the triples and load them to an RDFlib graph
graph = morph_kgc.materialize(config)

# work with the graph
graph.query(' SELECT DISTINCT ?classes WHERE { ?s a ?classes } ')
```

Running as a library is slower compared to command line since loading the RDF to RDFlib becomes a bottleneck and it does not parallelize. Note that there are some configuration parameters that are not taken into account when using Morph-KGC as a library such as those related to [output](https://github.com/oeg-upm/Morph-KGC/wiki/Engine-Configuration#output).

## Service

Morph-KGC is also available as a service. At this moment, this option only allows CSV files as input data sources. Check the service [here](https://morph.oeg.fi.upm.es/demo/morph-kgc).