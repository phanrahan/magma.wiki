# Python
We recommend using a virtual environment to manage the hackathon dependencies. This will help us debug setup issues.

First, create a top-level directory to host all the code for this hackathon
```
$ mkdir magma_hackathon
$ cd magma_hackathon
```

We will need python (we recommend 3) and pip (python's package manager). Here are two common ways to install them:
### MacOS/Homebrew
```
$ brew install python3
```

### Ubuntu
```
$ sudo apt-get install python3 python3-pip
```

Install virtualenv. For Python 2, replace `pip3` with `pip`. `--user` installs to a local directory (does not need sudo)
```
$ pip3 install --user virtualenv
```

Create a virtual environment
```
$ virtualenv magma_venv -p python3  # replace python3 with the version of Python you'd like to use
```

# magma, mantle, loam
Follow the [magma setup instructions](https://github.com/phanrahan/magma#setup)
Follow the [mantle setup instructions](https://github.com/phanrahan/mantle#setup)
Follow the [loam setup instructions](https://github.com/phanrahan/loam#setup)