# Hardware

Lots of memory and an NVidia GPU supporting CUDA is required (specifics after I get it running).

# Software

Requires Python 3 (though Mr. Holden indicates 2.7 would likely work with a bit of editing).

Installed Python 3.6.4 (x64) from https://www.python.org/downloads/windows/

It can be installed with Python added to the PATH or that can be setup after install. 
PATH needs both 
* (your user dir)\AppData\Local\Programs\Python\Python36 (for python.exe)
* (your user dir)\AppData\Local\Programs\Python\Python36\Scripts (for pip)

pip install the following
* virtualenv
* virtuanenvwrapper-win (docs here https://virtualenvwrapper.readthedocs.io/en/latest/index.html)

Make a virtualenv, project directory and switch to it:
mkproject <proj name>

This might (by default) use the system install of Python. 3.6 we installed.

Now install the application specific packages into the virtualenv.

pip install (this is per the README from Mr. Holden):
* numpy
* scipy
* Pillow
* theano

The code is based on the (now classic) Theano ML/DL computation framework and in particular its support for tensor math on GPUs. 

Windows installation docs here
http://deeplearning.net/software/theano/install_windows.html

Installing Theano itself is easy, but adding GPU support requires installing CUDA from NVidia, and installing libgpuarray (a specific version).
