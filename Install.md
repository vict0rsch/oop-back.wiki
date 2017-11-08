# Outline

This project uses python 3.6

The only required step is to install packages. I however highly recommend you work inside a virtual environment.

## Installs

1. Install [`virtualenv`](https://virtualenv.pypa.io/en/stable/installation/) `$ [sudo] pip install virtualenv`
2. Install [`autoenv`](https://pypi.python.org/pypi/autoenv) `$ [sudo] pip install autoenv`


## Setup

1. Get the repo (clone/fork/download)
2. Go there
3. run `python -m venv oop_venv` 
    * replace `python` by whatever command of yours leads to Python 3.6 (may be `python3.6 -m venv oop_venv` for instance`)
4. run `source ./oop_venv/bin/activate`
5. Your command prompt shoud have changed, displaying now `(oop_venv)` somewhere.
6. Check that python and pip have been changed to the virtualenv's versions not your global ones
    * `which python` -> `blabla/oop_venv/bin/python`
    * `which pip` -> `blabla/oop_venv/bin/pip`
    * If not, see Issues
7. `pip install -r requirements.txt`
Now you have a new folder called `oop_venv` containing all the python dependencies we'll need

## Checks

## Issues

### Anaconda
UserWarning: Attempting to work in a virtualenv. If you encounter problems, please install IPython inside the virtualenv.

### Anaconda3
no pip
