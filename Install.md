# Outline

This project uses python 3.4.3

The only required step is to install packages listed in `requirements.txt`. I however highly recommend you work inside a virtual environment.

## Installs

1. Install [`virtualenv`](https://virtualenv.pypa.io/en/stable/installation/) `$ [sudo] pip install virtualenv`
2. Install [`autoenv`](https://pypi.python.org/pypi/autoenv) `$ [sudo] pip install autoenv` or use `brew` on macOS


## Setup

Get the repo (clone/fork/download) and go there.

Run the following (replace `python` by whatever command of yours leads to Python 3.4 (may be `python3.4 -m venv oop_venv` for instance`)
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
```

Finally, install packages:

```
oop-back (oop_venv) $ pip install -r requirements.txt
```

**Bravo**! You now have a new folder called `oop_venv` containing all the python dependencies we'll need

### Autoenv

Notice that in the repo there is a `.env` file. `autoenv` will run it when you **enter** this directory. As this file's first line is `source oop_venv/bin/activate`, you do not have to manually `source activate` the virtualenv everytime you decide to work on *OOP*! 

The first time you enter the repo you'll see this warning:

```
autoenv:
autoenv: WARNING:
autoenv: This is the first time you are about to source /Users/victor/Documents/OpenOwnershipProject/goop/oop-back/.env:
autoenv:
autoenv:     --- (begin contents) ---------------------------------------
autoenv:     source oop_venv/bin/activate
autoenv:     export FLASK_APP="run.py"
autoenv:     export SECRET="some-very-long-string-of-random-characters-CHANGE-TO-YOUR-LIKING"
autoenv:     export APP_SETTINGS="config.DevelopmentConfig"
autoenv:     export DATABASE_URL="postgresql://localhost/oop_dev"
autoenv:
autoenv:     --- (end contents) -----------------------------------------
autoenv:
autoenv: Are you sure you want to allow this? (y/N)
```
Just say `y`.

Be aware however that you do have to run `$ deactivate` to leave the virtualenv.

## Issues

### Autoenv

https://github.com/kennethreitz/autoenv/issues/41

### Anaconda

If, running `ipython` or another command you see : 

> UserWarning: Attempting to work in a virtualenv. If you encounter problems, please install IPython inside the virtualenv.

It means litterally what's written: the `ipython` which is running is not the virtualenv's one but your global Anaconda one. If you ran the installation steps above, try deactivating and reactivating the environment and check that the command you're running is indeed installed *via* the virtualenv's `pip`

##### No `ensurepip`
If you are using Anaconda, you may see the following issue when running `python -m venv oop_venv` :

> Error: Command '['some/location/oop-back/oop_venv/bin/python', '-Im', 'ensurepip', '--upgrade', '--default-pip']' returned non-zero exit status 1.

This message means `ensurepip` is not installed as a python package. The fix is easy: the virtualenv was duely created but without pip because python could not "ensure" its presence. You have to manually install pip as explained : [https://stackoverflow.com/questions/38524856/anaconda-3-for-linux-has-no-ensurepip](https://stackoverflow.com/questions/38524856/anaconda-3-for-linux-has-no-ensurepip). Be careful to have `oop_venv` activated so that the `python` interpreter you use is the virtualenv's not your global one when running `python get-pip.py`



