## Installation

You can download and install spaxelsleuth in one of the following ways:

### Option 1: use `pip`

Download and install from github using pip as follows:
```
pip install git+https://github.com/hzovaro/spaxelsleuth.git
```

### Option 2: download and install the source files manually 

* click [Download Zip](https://github.com/hzovaro/spaxelsleuth.git) on the front page of the GitHub repo, or
* clone into the git repository using
```
git clone https://github.com/hzovaro/spaxelsleuth.git
```
and then install using 
```
python setup.py install
```
in the top-level spaxelsleuth directory.

## Requirements 

`spaxelsleuth` has been tested only in **python 3.10**. I cannot guarantee that it will work with earlier versions of python. I recommend creating a python 3.10 virtual environment using e.g. conda and then installing the prerequisite packages.

`spaxelsleuth` requires the following packages to run:
* astropy
* extinction
* ipympl (*only required for example notebooks*)
* logging
* matplotlib
* pandas
* pytables
* scipy
* tqdm
A full list of required packages is given in `requirements.txt`. 
 
