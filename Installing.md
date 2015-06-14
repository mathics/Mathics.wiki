**Note:** setuptools will install the dependcies for you automatically. If you would prefer to do this manually, using a package manager for example, the dependencies are listed in `setup.py`.

Installing Mathics (on Ubuntu)
------------------------------

Get [Python](http://www.python.org/) if you don't have it already (you probably have it if you're on Linux or a Mac). In addition, you need some libraries. Get them using

    apt-get install python-dev libsqlite3-dev python-setuptools

or something equivalent.

[Dowload Mathics](https://github.com/mathics/Mathics/releases/latest)

Unpack it, change to the corresponding directory, and then (as root):

    python setup.py install

Now, you can run your local Mathics server with

    mathicsserver

or the console version with

    mathics