To build the documentation you'll first have to download the development branch. See [[Getting-the-bleeding-edge]] for details on how to do this.

Before you start you'll have to install a few extra packages. You will need imagemagick, asymptote and a few latex related packages. This can be performed with

```bash
apt-get install asymptote imagemagick texlive-latex-extra texlive-latex3 texlive-fonts-recommended latexmk
```

In the Mathics source code directory run:

```bash
python mathics/test.py -o
```
This will run all the tests and save the relevant output data. Then run:

```bash
python mathics/test.py -t
```

which builds the needed tex files. We are now almost ready to build the pdf. Execute:

```bash
cd mathics/doc/
./images.sh
```

to construct the Mathics logo.
Assuming everything worked, the documentation can now be built

```bash
cd tex/
make latex
```

Known Issues
-----------
There is a bug [1] in asymptote 2.24, which may cause the creation of the 3D graphics to fail.
The current workaround is either to downgrade to 2.23 or pass the `-render=0` command line option to `asy`.

[1] http://sourceforge.net/p/asymptote/bugs/162/