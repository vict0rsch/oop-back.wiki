# Outline

This project uses python 3.6

The only required step is to install packages. I however highly recommend you work inside a virtual environment.

## Installs

1. Install [`virtualenv`](https://virtualenv.pypa.io/en/stable/installation/) `$ [sudo] pip install virtualenv`
2. Install [`autoenv`](https://pypi.python.org/pypi/autoenv) `$ [sudo] pip install autoenv`


## Setup

Get the repo (clone/fork/download) and go there.

Run the following (replace `python` by whatever command of yours leads to Python 3.6 (may be `python3.6 -m venv oop_venv` for instance`)
```
oop-back $ python -m venv oop_venv
```
Then run
```
oop-back $ source ./oop_venv/bin/activate
```
Your command prompt shoud have changed, displaying now `(oop_venv)` somewhere. You should also check that python and pip have been changed to the virtualenv's versions not your global ones (if not, see **Issues**):

```
oop-back (oop_venv) $ which python
location/to/oop-back/oop_venv/bin/python

oop-back (oop_venv) $ which pip
location/to/oop-back/oop_venv/bin/pip


Finally, install packages:
```
oop-back (oop_venv) $ pip install -r requirements.txt
```
**Bravo**! You now have a new folder called `oop_venv` containing all the python dependencies we'll need

## Checks

## Issues

### Anaconda
UserWarning: Attempting to work in a virtualenv. If you encounter problems, please install IPython inside the virtualenv.

### Anaconda3
no pip
