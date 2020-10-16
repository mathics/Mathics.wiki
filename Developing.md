To start developing, check out the source directory. Run

```
$ python setup.py develop
```

This will temporarily overwrite the installed package in your Python library 
with a link to the current source directory. In addition, you might want to 
start the Django development server with

```
$ python manage.py runserver
```

or

```
$ make runserver
```

It will restart automatically when you make changes to the source code.