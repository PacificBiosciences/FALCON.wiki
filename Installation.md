Here is the environment this example is used to construct a user space
python `virtualenv` for running Falcon.

```
$ uname -a
Linux login14-biofx 3.13.0-24-generic #47-Ubuntu SMP Fri May 2 23:30:00 UTC 2014 x86_64 GNU/Linux

$ gcc --version
gcc (Ubuntu 4.8.2-19ubuntu1) 4.8.2
Copyright (C) 2013 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

$ python --version
Python 2.7.6

# I do plan to move to Python 3 sometime.
```

Running `virtualenv` in a shared directory across the computational nodes:

```
$ cd installation_dir
$ virtualenv --no-site-packages  --always-copy   installation_dir/fc_env
New python executable in /home/UNIXHOME/jchin/task2014/falcon_pb_github/fc_env/bin/python
Installing setuptools, pip...done.
```

Activate the virtual environment,
```
$ . installation_dir/fc_env/bin/activate
(fc_env) $ which python
installation_dir/fc_env/bin/python
```

We will need two python packges `pypeFLOW` and `FALCON` and we need compile the
DALINGER code and put the binary executables into the virtual environment.

Here is a simple shell script that creates the environment and installs the
packages:
```
FC=$PWD
virtualenv --no-site-packages  --always-copy   $FC/fc_env
. $FC/fc_env/bin/activate

git clone https://github.com/PacificBiosciences/FALCON.git
cd FALCON
#git checkout master  # default branch
git submodule update --init

cd pypeFLOW
python setup.py install
cd ..

python setup.py install

cd DAZZ_DB/
make
cp DBrm DBshow DBsplit DBstats fasta2DB $FC/fc_env/bin/
cd ..

cd DALIGNER
make
cp daligner daligner_p DB2Falcon HPCdaligner LA4Falcon LAmerge LAsort  $FC/fc_env/bin
cd ..

cd ..
```

Here is a quick test to try it out for a simple E. coli assembly:
```
. $FC/fc_env/bin/activate
mkdir ecoli_test
cd ecoli_test/
mkdir data
cd data
wget https://www.dropbox.com/s/tb78i5i3nrvm6rg/m140913_050931_42139_c100713652400000001823152404301535_s1_p0.1.subreads.fasta
wget https://www.dropbox.com/s/v6wwpn40gedj470/m140913_050931_42139_c100713652400000001823152404301535_s1_p0.2.subreads.fasta
wget https://www.dropbox.com/s/j61j2cvdxn4dx4g/m140913_050931_42139_c100713652400000001823152404301535_s1_p0.3.subreads.fasta
cd ..
find data -name "*.fasta" > input.fofn
cp $FC/FALCON/examples/fc_run_ecoli.cfg .
fc_run.py fc_run_ecoli.cfg
```
