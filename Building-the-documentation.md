To build the documentation you'll first have to download the development branch. See [[Getting-the-bleeding-edge]] for details on how to do this.

Note that all optional modules are required to build the docs, see [#609](../issues/609). In practice this means that the docs can only be built with Python2

Before you start you'll have to install a few extra packages. You will need imagemagick, asymptote and a few latex related packages. This can be performed with

```bash
apt-get install inkscape asymptote imagemagick texlive-latex-extra texlive-latex3 texlive-fonts-recommended latexmk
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
- There is a bug ([report](http://sourceforge.net/p/asymptote/bugs/162/)) in asymptote 2.24, which may cause the creation of the 3D graphics to fail.
The current workaround is either to downgrade to 2.23 or pass the `-render=0` command line option to `asy` (added to `mathics/doc/tex/latexmkrc`)

- If you see the bug `plain Label.asy: 670.23: reading array of length 2 with out-of-bounds index 2` or similar I don't know how to fix it. It's an asymptote bug with labels in 3D graphics. The current workaround is to comment out all the labels in `mathics/doc/tex/documentation.tex` for 3D images:
```
sed -i 's_^label_// label_g' documentation.tex
sed -i 's_^// label("$_label("$_g' documentation.tex
```

-  Trying to build the docs with a missing dependency will fail when building the pdf, see [#609](../issues/609):
```
./documentation.tex:7880: LaTeX Error: Something's wrong--perhaps a missing \it
em.

See the LaTeX manual or LaTeX Companion for explanation.
Type  H <return>  for immediate help.
 ...                                              
                                                  
l.7880 \end{tests}
                  
? 
``` 