# Configuring your Mac for LIGO DetChar with Python
© Duncan Macleod [duncan.macleod@ligo.org] (2014)

## Installing macports on Mac OS (10.9)
The following instructions are specific to Mac OS X Mavericks (10.9). See the actual MacPorts install instructions for instructions for older versions of Mac OS X.
You can install MacPorts as follows:

* Install Xcode from the Mac App Store (you will need an Apple ID),
* Install the Xcode command-line tools:
```bash
$ xcode-select --install
```
* Accept the Xcode license:
```bash
$ sudo xcodebuild -license
```
* Install MacPorts using the OS X 10.9 installer (.pkg download).
This process installs the ``port`` utility.

To access the manual, open a Terminal and run
```bash
$ man port
```
The MacPorts Guide gives complete additional documentation on the port command and how to use it.

## Keeping ports up-to-date
It is important to keep your software up-to-date, mainly to pick up any security flaws in older code.

With that in mind, you can tell MacPorts to find out what ports are out-of-date by running:
```bash
$ sudo port selfupdate
```
Note the use of sudo. All ports must be installed in system directories (not user directories), and so you need to prefix with sudo all port operations that will modify or install new files.

If sudo port selfupdate finds new versions of any ports to install, it will report the following:

The ports tree has been updated. To upgrade your installed ports, you should run
```bash
$ port upgrade outdated
```
You should follow that instruction, remembering to prefix the port command with sudo:
```
$ sudo port upgrade outdated
```

## Installing Python with MacPorts
The recommended Python version for LIGO-related work on Mac OS is 2.7.

To install Python 2.7 with Macports:
```bash
$ sudo port install python27 python_select
$ sudo port select --set python python27
```
The `python_select` port is a useful extra that allows you to run the second command, which sets up a symbolic link such that when you run python from your Terminal you get version 2.7.

## Installing the recommended packages
There is a set of packages that are absolutely recommended for doing most things LIGO-science-related in Python

They are:

* [IPython](http://ipython.org): vector algebra, array operations
* [NumPy](http://numpy.org): vector algebra, array operations
* [SciPy](http://scipy.org): signal processing
* [Matplotlib](http://matplotlib.org): plotting
* [Astropy](http://astropy.org): general astronomy, including astrophysical time conversion, units, FITS reading/writing
* [GLUE](https://www.lsc-group.phys.uwm.edu/daswg/projects/glue.html): reading/writing LIGO_LW-format XML, manipulating segment lists, querying the segment database
* [Kerberos](http://web.mit.edu/kerberos/): the authentication protocol used by the LIGO NDS2 service
* [NDS2](https://www.lsc-group.phys.uwm.edu/daswg/projects/nds-client.html): downloading LIGO/Virgo data

To install these with MacPorts:
```bash
$ sudo port install py27-ipython py27-numpy py27-scipy py27-matplotlib +latex +dvipng texlive-latex-extra py27-astropy glue kerberos5 py27-pykerberos nds2-client
$ sudo port select --set ipython ipython27
```
The added ``+latex`` indicates we would like to install the ``'latex'`` variant of the ``matplotlib`` port, an optional add-on that is used for rendering text in figures with LaTeX.

These packages each have a set of dependencies that will be gracefully handled by MacPorts, so don't be worried when the actual number of packages that gets installed is much higher

## Installing Python packages that aren't in MacPorts
### ...or installing when you're not the administrator

pip is the recommended tool for installing Python packages on any system, and is by far the easiest way of installing Python packages when you aren't the system administrator (can't run commands with sudo).

You can install pip with MacPorts as follows:
```bash
$ sudo port install py27-pip
$ sudo port select --set pip pip27
```
Then you can use pip to install a huge number of Python packages without needing to use sudo:

```bash
$ pip install <package> --user
```
Here the ``--user`` option tells the pip command to install the code into the default directory for a single user - rather than trying to install into the default directory for the system.

On Mac OS, the Python user path is under
```
~/Library/Python/2.7/
```
while on Linux, the Python user path is under
```
~/.local
```
Python knows about these paths by default, so you don't need to bother with the ``PYTHONPATH`` environment variable when using this setup.

However, the shell doesn't know about these directories, so, if you install a package that has command-line binaries, you will need to add the user path to the PATH as follows.

On Mac OS:
```bash
$ export PATH=${HOME}/Library/Python/bin:${PATH}
```
and on linux:
```bash
$ export PATH=${HOME}/.local/bin:${PATH}
```
Note: From this point on, this document is not specific to Mac OS.

## Installing GWpy
GWpy is a Python package for gravitational-wave data analysis and detector characterisation.

This is a development project that has not yet been packaged for MacPorts, but can easily be install using the pip tool:
```bash
$ pip install --pre gwpy --user
```
The ``--pre`` option tells pip that the package we want is a pre-release - ``pip`` won't install pre-release code by default.

From this point, you should be able to run ipython and test the following code snippet:
```python
>>> import gwpy
>>> print(gwpy.__version__)
```
You should see something like :
```python
'0.1a2'
```
indicating that you have GWpy version 0.1 alpha-release 2.


You should now have GWpy installed, with all the bells and whistles in order to at least use NDS2 to download and manipulate LIGO data.
Further information about how to use GWpy is found in the documentation.

## Useful resources and tutorials
* [The Python Tutorial](https://docs.python.org/2/tutorial/): the official introduction to Python
* [codeacademy](http://www.codecademy.com/tracks/python): a nice, third-party beginner's introduction to the Python programming language
* [Practical Python for Astronomers](http://python4astronomers.github.io/): a nice introduction to ipython, numpy, scipy, matplotlib, and astropy
* [GWpy Examples](https://gwpy.github.io/docs/stable/examples/): the set of worked examples from the GWpy documentation
* [Style Guide for Python Code (PEP 8)](http://legacy.python.org/dev/peps/pep-0008/): the style guide for writing Python modules, as written by the creator of Python