# `test.py`

Currently testing and creating documentation are intertwined. Sometime after release 1.1.0, these will get separated better and made more modularized.

The program that does both creates documentation and run tests is `mathics/test.py`.  It is run as a command-line program. Run 

```
$ python mathics/test.py --help
```

for information on this program. 

The file `mathics/doc/tex/data` is created from running `test.py` and is used both in the Django interface as well for creating the PDF that appears in https://mathics.org/mathics-1.1dev.pdf. 

# Writing doctests tests.

The docstrings for various built-ins have docstrings that are marked up and used to create documents. The module `mathics/doc.py` reads the docstrings.

The `DocTest` class handles testing. Here are its formatting rules:

* `>>` Marks test case; it will also appear as part of the documentation.
* `#>` Marks test private or one that does not appear as part of the documentation.
* `X>` Shows the example in the docs, but disables testing the example. 
* `S>` Shows the example in the docs, but disables testing if environment variable `SANDBOX` is set.
* `=` Compares the result text.
* `:` Compares an (error) message.
* `|` Prints output.



