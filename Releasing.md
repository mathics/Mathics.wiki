Draft

Release
=======
On poeschko/Mathics master branch. For each release candidate:
* update `__version__` in `mathics/version.py`
* update in `CHANGES.rst`.
* Tag the final release on Github.

Post-Release
============
* Build the docs and upload to mathics.org (see [[Building the documentation]])
* Build the windows binaries and upload them to mathics.org
* Upload to PyPI
* Update mathics.org front page
* Roll the new version to mathics.net
* Announce release on Google-Groups pages (mathics-devel and mathics-users)