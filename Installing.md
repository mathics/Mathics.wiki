**Note:** setuptools will install the dependencies for you automatically. If you would prefer to do this manually, using a package manager for example, the dependencies are listed in `setup.py`.

Installing Mathics (on Ubuntu)
------------------------------

Get [Python](http://www.python.org/) if you don't have it already (you probably have it if you're on Linux or a Mac). In addition, you need some libraries. Get them using

    apt-get install python-dev libsqlite3-dev python-setuptools

or something equivalent.

[Download Mathics](https://github.com/mathics/Mathics/releases/latest)

Unpack it, change to the corresponding directory, and then (as root):

    python setup.py install

Now, you can run your local Mathics server with

    mathicsserver

or the console version with

    mathics

Installing Mathics (Windows)
-----------------------------

install [python2.7](https://www.python.org/downloads/), [setuptools](https://pypi.python.org/pypi/setuptools#windows-simplified) and [pip](https://pip.pypa.io/en/latest/installing/) then run

    "C:\Python27\Scripts\pip.exe" install python-dateutil argparse mpmath ply django==1.6 sympy==0.7.6

Download [mathics](https://github.com/mathics/Mathics/releases/latest) extract and run

    C:\Python27\python.exe setup.py install

Run `"C:\Python27\Scripts\mathicsserver" -p 314` or `C:\Python27\Scripts\mathics`