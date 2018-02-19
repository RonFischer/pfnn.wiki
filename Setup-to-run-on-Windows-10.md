As the code depends on CUDA its clearly going to need an NVidia GPU.

Requires Python 3 (though Mr. Holden indicates 2.7 would likely work).

Installed Python 3.6.4 (x64) from https://www.python.org/downloads/windows/

It can be installed with Python added to the PATH or that can be setup after install. 
PATH needs both 
* <user>\AppData\Local\Programs\Python\Python36 (for python.exe)
* <user>\AppData\Local\Programs\Python\Python36\Scripts (for pip)

pip install the following
* virtualenv
* virtuanenvwrapper-win

mkproject <proj name>
cdvirtualenv <proj name>

pip install the following in this project (this is per the README from Mr. Holden):
* numpy
* scipy
* Pillow
* theano

Next up we need CUDA and cudaNN... more here once I find them :-)

