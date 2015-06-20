# Detailed steps for installation
We *strongly* recommend that you try our integration modules:

* **FALCON-make** for building
* **FALCON-examples** for testing
* **FALCON-integrate** for consistent git-submodule revisions
  * https://github.com/PacificBiosciences/FALCON-integrate
  * https://github.com/PacificBiosciences/FALCON-integrate/wiki

However, if you want to use your own system for building or testing, read on.

## Linux environment
Here is the environment used in this example, to construct a user-space
python `virtualenv` for running Falcon.
```shell
uname -a
## Linux login14-biofx 3.13.0-24-generic #47-Ubuntu SMP Fri May 2 23:30:00 UTC 2014 x86_64 GNU/Linux

gcc --version
## gcc (Ubuntu 4.8.2-19ubuntu1) 4.8.2
## Copyright (C) 2013 Free Software Foundation, Inc.
## This is free software; see the source for copying conditions.  There is NO
## warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

python --version
## Python 2.7.6

# We do plan to move to Python 3 sometime.
```

## Python virtualenv
We install everything as a Python `virtualenv` in a shared directory across the computational nodes

## Git submodules
We will need two python packges, `pypeFLOW` and `FALCON`, and we need to compile the
**DALINGER** and **DAZZ_DB** code and put the binary executables into the virtual environment.

These are all [*git submodules*](http://www.git-scm.com/book/en/v2/Git-Tools-Submodules)
of **FALCON-integrate**.