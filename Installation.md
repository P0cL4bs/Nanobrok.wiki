# Installation

The python version for install nanobrok-server is high python 3.6 (I recommand this version). If you just want to use the tool, you can install Nanobrok-server in a few different ways according to what you find easiest.

- virtualenv
- docker

# Virtualenv

The nanobrok-server can be to install easily using the virtualenv, you should be install the virtualenv your python version.

### Installing virtualenv

Installing a virtualenv is done using pip, Python's package manager. follow a google tutorial how to install pip your Operational system (OS).

``` console
pip install virtualenv
```

Next step is create your local enverioment with command bellow:

``` console
virtualenv -p python3.6 venv
```

### Activating a virtualenv

After creating a virtualenv, we need to activate it so that we can install the necessary project packages. For this, we use the following command:

- source venv/bin/activate (Linux ou macOS)
- venv/Scripts/Activate (Windows)

### Installing packages

With virtualenv enabled, we can install the necessary packages using the PIP itself:

``` console
pip install -r requirements.txt
```
