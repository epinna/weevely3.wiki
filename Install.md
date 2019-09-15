## Installation

Clone the repository using a git client, or download the latest snapshot [here](https://github.com/epinna/weevely3/archive/master.zip).

### Linux

The following example runs on a Debian/Ubuntu derived Linux environments with Python version >= 2.7.10.

```bash
# Make sure that the python package manager and yaml libraries are installed
$ sudo apt-get install -y g++ python2.7 python-pip libyaml-dev python-dev libncurses5-dev
# Install requirements from within the weevely3/ folder
$ cd weevely3/
$ sudo pip install -r requirements.txt --upgrade
```

### OS X

OS X requires to install manually `gnureadline` Python package.

```bash
$ sudo pip install gnureadline
$ cd weevely3/
$ sudo pip install -r requirements.txt --upgrade
```

### Windows

The following example runs on Microsoft Windows 7 with Python version 2.7, and likely on other Windows version. First of all, install Python 2.7 and pip package manager using `ez_setup.py` as explained in this [guide](http://docs.python-guide.org/en/latest/starting/install/win/).

```bash
# Enter in a folder which allows to call pip.exe usually C:\Python27\Scripts\ with no %PATH% set and
# install the following requirements
> pip install prettytable Mako PyYAML python-dateutil pyreadline PySocks --upgrade
```
