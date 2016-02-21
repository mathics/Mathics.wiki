Release
=======
On mathics/Mathics master branch. For each release candidate:
* update `__version__` in `mathics/version.py`
* update in `CHANGES.rst` and `AUTHORS.txt`
* Tag the final release on Github and upload the tar.gz and zip archives

Post-Release
============
* Build the docs and upload to mathics.github.io (see [[Building the documentation]])
* Roll the new version to the live mathics servers, e.g. mathics.net
* Announce release on Google-Groups pages (mathics-devel and mathics-users)
* Upload the release to PyPI