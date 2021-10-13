<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

In the following we provide different ways to install and run Morph-KGC. [Here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration) you can find out how to generate the configuration file. If you are using relational databases you may need to install additional libraries, check [here](https://github.com/oeg-upm/Morph-KGC/wiki/Relational-Databases).

## PyPi

PyPi is the fastest way to install Morph-KGC:
```
pip install morph-kgc
```

To run the engine and generate the output RDF, you just need to execute the following:
```
python3 -m morph_kgc configuration.ini
```

[Here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration) you can see how to generate the configuration file. It is also possible to run Morph-KGC as a library with [RDFlib](https://rdflib.readthedocs.io/en/stable/):

```python
import morph_kgc

# generate the triples and load them to an RDFlib graph
graph = morph_kgc.materialize('/path/to/configuration.ini')

# work with the graph
graph.query(' SELECT DISTINCT ?classes WHERE { ?s a ?classes } ')
graph.serialize(destination='result.ttl', format='turtle')
```

You can also provide the configuration file as a string:


```python
import morph_kgc

config = '''
            [CONFIGURATION]
            # use default values

            [DataSource1]
            source_type=RDB
            mappings=/path/to/mapping/mapping_file.rml.ttl
            db_url=mysql+pymysql://user:password@localhost:3306/db_name
'''

# generate the triples and load them to an RDFlib graph
graph = morph_kgc.materialize('/path/to/configuration.ini')

# work with the graph
graph.query(' SELECT DISTINCT ?classes WHERE { ?s a ?classes } ')
```

## From Source

You can also grab the latest source code from this GitHub repository. Clone this repository:
```
git clone https://github.com/oeg-upm/Morph-KGC.git
```

Access the root directory of the repository:
```
cd Morph-KGC
```

Install Morph-KGC:
```
python3 setup.py install
```

Finally, you can run the engine:
```
python3 -m morph_kgc configuration.ini
```

## Service

Morph-KGC is also available as a service. At this moment, this option only allows CSV files as input data sources. Check the service [here](https://morph.oeg.fi.upm.es/demo/morph-kgc).