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

## Testing
We will test by assembling reads from E. coli.

# Putting it all together
Here is a simple shell script that creates the environment, installs the
packages, and runs a simple test:
```sh
git clone git://github.com/PacificBiosciences/FALCON-integrate.git
cd FALCON-integrate
WORK=$PWD
FC=$WORK/fc_env

# Python virtualenv
virtualenv --no-site-packages  --always-copy   $FC
## New python executable in /home/UNIXHOME/jchin/task2014/falcon_pb_github/fc_env/bin/python
## Installing setuptools, pip, wheel...done.

# Activate the virtual environment.
. $FC/bin/activate
which python
## $WORK/fc_env/bin/python

# Fetch submodules.
git submodule update --init

## Submodule 'DALIGNER' (git://github.com/pb-jchin/DALIGNER.git) registered for path 'DALIGNER'
## Submodule 'DAZZ_DB' (git://github.com/pb-jchin/DAZZ_DB.git) registered for path 'DAZZ_DB'
## Submodule 'FALCON' (git://github.com/PacificBiosciences/FALCON.git) registered for path 'FALCON'
## Submodule 'pypeFLOW' (git://github.com/PacificBiosciences/pypeFLOW.git) registered for path 'pypeFLOW'

# Install dependencies.

cd pypeFLOW
python setup.py install
cd ..

cd FALCON
python setup.py install
cd ..

cd DAZZ_DB/
make
cp DBrm DBshow DBsplit DBstats fasta2DB $FC/bin/
cd ..

cd DALIGNER
make
cp daligner daligner_p DB2Falcon HPCdaligner LA4Falcon LAmerge LAsort  $FC/bin
cd ..

# Test the installation.
mkdir -p ecoli_test
cd ecoli_test/
mkdir -p data
cd data
wget https://www.dropbox.com/s/tb78i5i3nrvm6rg/m140913_050931_42139_c100713652400000001823152404301535_s1_p0.1.subreads.fasta
wget https://www.dropbox.com/s/v6wwpn40gedj470/m140913_050931_42139_c100713652400000001823152404301535_s1_p0.2.subreads.fasta
wget https://www.dropbox.com/s/j61j2cvdxn4dx4g/m140913_050931_42139_c100713652400000001823152404301535_s1_p0.3.subreads.fasta
cd ..
find data -name "*.fasta" > input.fofn
cp $WORK/FALCON-module/FALCON/examples/fc_run_ecoli.cfg .
fc_run.py fc_run_ecoli.cfg
```