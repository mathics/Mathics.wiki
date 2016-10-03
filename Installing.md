Requirements
------------
Mathics runs on Python 2.7 along with Python 3.3 and later. We also support PyPy. The requirements will be installed automatically if you use pip. They are also listed in [setup.py](https://github.com/mathics/Mathics/blob/master/setup.py).

Installing with pip
-------------------

The easiest way to install Mathics is with pip:

    pip install mathics

Running Mathics
---------------

Now, you can run your local Mathics server with

    mathicsserver

or the console version with

    mathics

Installing Mathics (Windows)
-----------------------------

install [python](https://www.python.org/downloads/), [setuptools](https://pypi.python.org/pypi/setuptools#windows-simplified) and [pip](https://pip.pypa.io/en/latest/installing/) then run

    "C:\Python27\Scripts\pip.exe" install python-dateutil argparse mpmath ply django==1.8 sympy==0.7.6

Download [mathics](https://github.com/mathics/Mathics/releases/latest) extract and run

    C:\Python27\python.exe setup.py install

Run `"C:\Python27\Scripts\mathicsserver" -p 314` or `C:\Python27\Scripts\mathics --colors nocolor`

Note: The commands are for Python 2.7 but Mathics also runs under Python 3.