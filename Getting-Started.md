<p align="center">
<img src="https://github.com/oeg-upm/morph-website/blob/master/morph-group/src/assets/logo.png" height="100" alt="morph">
</p>

In the following we provide different options to run Morph-KGC. [Here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration) you can find out how to generate the configuration file. If you are using relational databases you may need to install additional libraries, check [here](https://github.com/oeg-upm/Morph-KGC/wiki/Relational-Databases). To run Morph-KGC you will need **Python 3.7 or higher**.

## PyPi

PyPi is the fastest way to install Morph-KGC:
```
pip install morph_kgc
```

To run the engine you just need to execute the following:
```
python3 -m morph_kgc config.ini
```

Remember the you can find how to generate the config file [here](https://github.com/oeg-upm/Morph-KGC/wiki/Configuration).

## From Source

Clone this repository:
```
git clone https://github.com/oeg-upm/Morph-KGC.git
```

Access the directory of the repository:
```
cd Morph-KGC
```

Install the necessary libraries:
```
pip3 install -r requirements.txt
```

Access the directory with the source code:
```
cd src/morph_kgc
```

Run the the main script providing the configuration file:
```
python3 __main__.py config.ini
```