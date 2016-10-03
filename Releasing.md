Release
=======
On mathics/Mathics master branch. For each release candidate:
* update `__version__` in `mathics/version.py`
* update in `CHANGES.rst` and `AUTHORS.txt`
* Build the docs (see [[Building the documentation]])
* run `release.sh` to generate `mathics-VERSION.zip` and .tgz (stored in `build/`)
* Tag the final release on Github and upload the tar.gz and zip archives

Post-Release
------------
* Upload the docs
* Roll the new version to the live mathics servers, e.g. mathics.net
* Announce release on Google-Groups pages (mathics-devel and mathics-users)
* Update `__version__` to `NEXT_VERSION.dev0`

Upload the release to PyPI
--------------------------
Make a source distribution:
```bash
python setup.py sdist
```
Upload it to PyPI with twine
```bash
twine upload dist/Mathics-VERSION.tar.gz
```