To build the documentation you'll first have to download the development branch. See [[Installing-and-Running]] for details on how to do this.

Before you start you'll have to install a few extra packages. You will need imagemagick, asymptote and a few latex, xetex related packages. This can be performed with

```bash
apt-get install texlive-font-utils latexmk texlive-xetex lmodern inkscape texlive-latex-extra texlive-latex texlive-fonts-recommended asymptote
```

In the Mathics source code directory run:

```bash
make doc
```
This will run all the tests and save the relevant output data. Then run:
