## Requirements


Mathics runs on Python 3.6 or later. We also support PyPy 3.6 or later. Underneath Mathics relies on [sympy](https://www.sympy.org/en/index.html) which relies on [numpy](https://numpy.org). These and the other requirements will be installed automatically if you use the standard Python installer [`pip`](https://pip.pypa.io/en/stable/). They are also listed in [setup.py](https://github.com/mathics/Mathics/blob/master/setup.py).

## Installing

Several additional dependecies over what is described above if you want to:

* build the documentation (which needs `xetex`, etc.) 
* do full testing (which needs pytest, etc.)
* run the command-line interface
* run the Django 3.1 webserver (which needs SQLite, etc.)
`

Until we have a 1.1 release on PyPI, you have to either install from `git` or run from a docker container.

### Install from git

```
   $ git clone https://github.com/mathics/Mathics.git
   $ cd Mathics
   $ make install
```

Alternatively use `make develop` or `pip install -e` to run the code installed form where the source-code is checked out. In doing this, code changes in the source tree are reflected immediately when you rerun.

Of course, you may not want this, but instead want to run from a copy of the last stable code, so that's what `make install` does.

### OS-dependent packages

For the installation above you may need OS-specific packages.

For Debian/Ubuntu based systems: 

```
$ apt-get install python-dev libsqlite3-devp python-setuptools
```

as super-user, i.e. either after having issued `su` or by preceding the command with `sudo`).

On Mac OS X

```
$ brew install sqlite3
```

### From docker

As an alternative to building from source or installing a Python package, you can run pre-built code via [docker](https://www.docker.com). To download a copy of the docker image run: 

```
docker pull mathicsorg/mathics
```

However you this step is also done implicitly if you just issue the command to run the code. That invocation is given in the next section. 


## Running Mathics

### Running natively

After installing, you cn run your a local Mathics command-line interface with:

    $ mathics

Issue

```
    # mathics --help
```    

to see a list of options.

Also, see [mathicsscript](https://github.com/Mathics3/mathicsscript) for a more advanced command-line interface.

The current command-line interface is minimal and is planned to stay that way.
In particualr, it doesn't support graphics output. In the future though we hope to add this to `mathicsscript`.

So chances are you will want to run the fancier Django-based web server. Do this with:

    $ mathicsserver

The first time this command is run it will create the database file for saving your sessions. Issue

```
  $ mathicsserver --help
```  
to see a list of options.

You can set the used port by using the option `-p`, as in:

```
$ mathicsserver -p 8010
```

The default port for Mathics is 8000. Make sure you have the necessary privileges to start an application that listens to this port. Otherwise, you will have to run Mathics as super-user.

By default, the Web server is only reachable from your local machine. To be able to access it from another computer, use the option `-e`.

However, the server is only intended for local use, as it is a security risk to run it openly on a public Web server! 

### Running via docker


Another way to run `mathics` is via [docker](https://www.docker.com) using the `Mathics docker image https://hub.docker.com/repository/docker/mathicsorg/mathics on dockerhub.

To run the command-line interface using docker image:

```
   $ docker run --rm -it --name mathics-cli -v /tmp:/usr/src/app/data mathicsorg/mathics --mode cli
```

If you want to add options add them at then end preceded with `--`: for example:

```
   $ docker run --rm -it --name mathics-cli -v /tmp:/usr/src/app/data mathicsorg/mathics --mode cli -- --help
```

In the above you are running `mathicsscript` (the enhanced CLI), not `mathics`.

To run the Django 3.1-web interface using docker image run:

```
   $ docker run --rm -it --name mathics-web -p 8000:8000 -v /tmp:/usr/src/app/data mathicsorg/mathics --mode ui
```

Consult the [docker-run command](https://docs.docker.com/engine/reference/run/) for information about changing external port number and other for other `docker run` options.

Also see the previous section on security limitations.

This dockerization was modified from [`sealemar/mathics-dockerized`](https://github.com/sealemar/mathics-dockerized). See that for more details on how this works.


