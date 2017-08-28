# Python
We recommend using a virtual environment to manage the hackathon dependencies. This will help us debug setup issues.

First, create a top-level directory to host all the code for this hackathon
```
$ mkdir magma_hackathon
$ cd magma_hackathon
```

We will need python (we recommend 3), pip (python's package manager), and verilator (to run tests). Here are two common ways to install them:
### MacOS/Homebrew
```
$ brew install python3 verilator
```

### Ubuntu
```
$ sudo apt-get install python3 python3-pip verilator
```

## Virtual Environment

Install virtualenv. For Python 2, replace `pip3` with `pip`.
```
$ sudo pip3 install virtualenv
```

Create and activate a virtual environment (replace `python3` with your desired Python). **NOTE:** You will will need to run the `source magma_venv/bin/activate` command every time you start a new shell.
```
$ virtualenv magma_venv -p python3
$ source magma_venv/bin/activate
```
Later, you can deactivate the virtual environment with the command `deactivate`.

With the virtual environment activated, `pip` and `python` will point to a "virtual" version setup specifically for this hackathon. **NOTE:** following the installation steps for the magma packages, remember to use `pip` and not `pip3`.

# Setup
Follow these following guides for setting up magma's Python package ecosystem. Note, when you've finished one repository, be sure to run `cd ..` to install the next repository in your top-level hackathon directory.
* [magma](https://github.com/phanrahan/magma#setup)
* [mantle](https://github.com/phanrahan/mantle#setup)
* [loam](https://github.com/phanrahan/loam#setup)

To follow along with the notebook examples, install jupyter.  Read the [jupyter documentation](http://jupyter-notebook.readthedocs.io/en/latest/) for more information.
```
$ pip install jupyter
$ cd magma/notebooks
$ jupyter notebook  # starts the notebook server, view it in your browser
```

To program the icestick, you will need to install the icestorm toolchain. Follow the instructions on the [icestorm website](http://www.clifford.at/icestorm/) under "Where are the Tools? How to install?". MacOS users be sure to read [these notes](http://www.clifford.at/icestorm/notes_osx.html)


### ATTENTION MAC USERS
Please read these [notes](http://www.clifford.at/icestorm/notes_osx.html)

One annoying problem on the Mac is the FTDI drivers.

There are three different FTDI drivers for OSX:
1. Apple
2. FTDI
3. open-source

In order to use the icestorm programmer (`iceprog`), you will need to unload the Apple and FTDI drivers.

```
$ sudo kextunload -b com.apple.driver.AppleUSBFTDI
```

To reload the driver later, substitute `kextunload` with `kextload` in the above command reload.

**NB:** You will need to do this again after restarting.


To use the coreir backend, follow the [coreir installation guide](https://github.com/rdaly525/coreir/blob/master/INSTALL.md)