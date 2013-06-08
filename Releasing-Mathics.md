Pre-Release
==========
* update VERSION mathics/settings.py
* update CHANGES.rst

Release
=======
* Create a new branch for the release candidate
* Tag the release on github

Post-Release
============
* Build the docs `python mathics/test.py -t` and upload to mathics.org
* Build the windows binaries and upload them to mathics.org
* Upload to PyPI
* Update mathics.org front page
* Roll the new version to mathics.net
* Announce release on Google-Groups pages (mathics-devel and mathics-users)