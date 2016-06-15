This is a detailed explanation of the steps, in case you have trouble. But please just try to follow [our Installation Guide](https://github.com/PacificBiosciences/FALCON/wiki/Setup:-Installation-and-Environment).

# Detailed example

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
cp DBrm DBshow DBsplit DBstats DBdump fasta2DB $FC/bin/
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
cp $WORK/FALCON-integrate/FALCON/examples/fc_run_ecoli.cfg .
fc_run.py fc_run_ecoli.cfg
```