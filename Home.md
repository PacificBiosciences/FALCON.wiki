Welcome to the FALCON wiki!


Plan for Next Falcon Release (v0.3) 
===================================

- Integrate latest Gene Myers' daligner code (Apr. 2015)
- New consensus code which process diploid genome better
- Logging for tracking job submission
 
Tips for Restarting Jobs with Falcon
====================================

Falcon used a [workflow engine](https://github.com/pb-jchin/pypeFLOW) 
to track dependencies.  For small workflow, one can track all files. 
In the context of genome assembly, because the design nature of Gene Myers' 
daligner code, it may  not be a good idea to track all output.  However, 
each task will generate some [sentinel](http://en.wikipedia.org/wiki/Sentinel_value) 
files to track the progress. The `fc_run.py` code tracks the progressive of
all tasks in the working directory.  It will only submit jobs where the 
dependencies are not satisfied.    

If you want to re-run the workflow when some jobs fails or try different parameters, 
you can restart the jobs by deleting the sentinel files and run `fc_run.py` again. 
However, it is very important to make sure all jobs you have submitted or running 
locally are deleted or killed. If you don't check it out, there will be multiple
jobs trying to write into the same files and the dependent structure tracked by
the sentinel files will be all messed up. You can get some error message which is
hard to interpret due to the not consistent states of the system.

Here are some receipts I typically use for my own work:

Re-generate the error corrected reads
-------------------------------------
```
rm -rf 0-rawreads/preads/ # or mv 0-rawreads/preads/ 0-rawreads/preads_old
rm -rf 1-preads_ovl/      # or 1-preads_ovl 1-preads_ovl_old
rm -rf 2-asm-falcon       # or mv 2-asm-falcon 2-asm-falcon_old 
fc_run.py fc_run.cfg      
```

Re-do pread overlaps
-------------------------------------
```
rm -rf 1-preads_ovl/      # or 1-preads_ovl 1-preads_ovl_old
rm -rf 2-asm-falcon       # or mv 2-asm-falcon 2-asm-falcon_old 
fc_run.py fc_run.cfg      
```

Re-do overlap to graph to contig
-------------------------------------
```
rm -rf 2-asm-falcon       # or mv 2-asm-falcon 2-asm-falcon_old 
fc_run.py fc_run.cfg      
```
For this, I actually typically modify the script `run_falcon_asm.sh`
inside `2-asm-falcon` especially for testing out different overlap
filtering parameters of `fc_ovlp_filter.py`

 