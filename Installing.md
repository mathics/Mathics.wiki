Get [Python](http://www.python.org/) if you don't have it already (you probably have it if you're on Linux or a Mac). In addition, you need some libraries. Get them using

    apt-get install python-dev libsqlite3-dev python-setuptools

or something equivalent.

[Dowload Mathics](http://mathics.org/release/mathics-0.6.0rc1.zip)

Unpack it, change to the corresponding directory, and then (as root):

    python setup.py install

To initialize your local Mathics server, run

    python setup.py initialize

as the user who you want to execute Mathics with (usually not as root).
Finally, you can run your local Mathics server with

    mathicsserver

or the console version with

    mathics