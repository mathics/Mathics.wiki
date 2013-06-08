(draft)

Release
=======
On poeschko/Mathics master branch. For each release candidate:
* update `VERSION` in `mathics/settings.py`
* update version number in `CHANGES.rst`.
* Tag the final release on Github.

Post-Release
============
* Build the docs `python mathics/test.py -t` and upload to mathics.org
* Build the windows binaries and upload them to mathics.org
* Upload to PyPI
* Update mathics.org front page
* Roll the new version to mathics.net
* Announce release on Google-Groups pages (mathics-devel and mathics-users)