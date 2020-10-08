Requirements
------------
Mathics runs on Python 3.6 or later. We also support PyPy 3.6 or later. The requirements will be installed automatically if you use pip. They are also listed in [setup.py](https://github.com/mathics/Mathics/blob/master/setup.py).

Installing
----------

There may be additional dependencies, especially if you want to build the documentation, or do full testing, or get the best performance using Cython.

Until we have a 1.1 release, you have to install from git

```
   $ git clone https://github.com/mathics/Mathics.git
   $ cd Mathics
   $ make install
```

Alternatively use `make develop or `pip install -e` to run the code installed form where the source-code is checked out. In doing this, code changes in the source tree are reflected immediately when you rerun.

Of course, you may not want this, but instead want to run from a copy of the last stable code, so that's what `make install` does.

Running Mathics
---------------

Now, you can run your local Mathics server with

    mathicsserver

or the console version with

    mathics

