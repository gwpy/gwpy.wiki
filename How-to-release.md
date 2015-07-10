This page describes the procedure for putting out a new release of GWpy.

1. Make sure everything is ready, and that there are no open issues or pull requests referencing either the specific release you are putting out, or the 'next release'

1. [Create a new release](https://github.com/gwpy/gwpy/releases/new) with the following tag

   ```
   vX.Y.Z
   ```

   where X, Y, and Z are the major, minor, and patch version numbers as defined by [Semantic Versioning](//semver.org) and the title `X.Y.Z`

1. pull the new tag, and build GWpy to verify that `/gwpy/version.py` gets generated with the correct information

   ```bash
   git pull
   python setup.py build
   vim gwpy/version.py
   ```

1. create a new distribution file, verify that it has the correct tag name and upload it to pypi

   ```bash
   python setup.py sdist upload
   ```

1. verify that [PyPi](https://pypi.python.org/pypi/gwpy/) has the new distribution

1. attach the new tarball to the github.com release you just created

1. [future] update the macports port to the new release version