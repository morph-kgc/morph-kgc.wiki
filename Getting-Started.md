<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

In the following we provide different options to run Morph-KGC. [Here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration) you can find out how to generate the configuration file. If you are using relational databases you may need to install additional libraries, check [here](https://github.com/oeg-upm/Morph-KGC/wiki/Relational-Databases). To run Morph-KGC you will need **Python 3.7 or higher**.

## PyPi

PyPi is the fastest way to install Morph-KGC:
```
pip install morph-kgc
```

To run the engine you just need to execute the following:
```
python3 -m morph_kgc configuration.ini
```

Remember that you can find how to generate the configuration file [here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration).

## From Source

You can also grab the latest source code from this GitHub repository:

Clone this repository:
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