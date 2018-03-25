**WORK IN PROGRESS** -- should be ready Monday.

# Falcon/pypeflow job-submission configuration
First, you can use either `.cfg` or `.json` for configuration.

## New-style config
**pypeflow-2.0.0** offers a new, more flexible way to configure job-submission via pypeflow.

You should be able to quite, alter any of these, and resume to see the new values take effect.
(This was a long-standing request from David Gordon.)

The `pypeflow` section should have the basics, and any defaults. Your have several choices.

### Blocking calls
This is simplest, and the first thing you should ever try:
```ini
[pypeflow]
pwatcher_type = blocking
submit = /bin/bash -c "${JOB_SCRIPT}"
```
If you want to separate stderr/stdout into each task-dir, for isolated debugging:
```ini
[pypeflow]
pwatcher_type = blocking
submit = /bin/bash -c "${JOB_SCRIPT}" > "${JOB_STDOUT}" 2> "${JOB_STDERR}"
```
Note that there is no `&`; these are foreground processes. Each will block the thread which calls one.

It is easy to construct such a string for your own job-submission system, as long as the system
provides a way to do "blocking" calls. E.g. SGE uses `-sync y` (and `-V` to pass the shell environment):
```ini
[pypeflow]
pwatcher_type = blocking
submit = qsub -S /bin/bash -sync y -V  \
  -q ${JOB_QUEUE}     \
  -N ${JOB_NAME}        \
  -o "${JOB_STDOUT}" \
  -e "${JOB_STDERR}" \
  -pe smp ${NPROC}    \
  -l h_vmem=${MB}M    \
  "${JOB_SCRIPT}"

JOB_QUEUE = myqueue
MB = 4000
NPROC = 4
```
By convention, we use `JOB_*` for most variables. However, `NPROC` and `MB` are special; those limit the resources, so the process itself will be informed. Aside from those, we generate the following automatically:
* `JOB_STDOUT`
* `JOB_STDERR`
* `JOB_SCRIPT`
* `JOB_NAME`
* (Some older aliases are also supported.)

You can provide default values for any of the substitutuion variables. (You can even define your own, but please use all-upper case.) And you can override these in the step-specific sections.
```ini
[pypeflow.step.cns]
NPROC = 24
MB = 2000
```
Currently, the falcon "steps" are:
* `da`
* `la`
* `cns`
* `pda`
* `pla`
* `asm` (aka `fc`)

For other examples, see [pypeFLOW configuration](https://github.com/PacificBiosciences/pypeFLOW/wiki/configuration).

### File-system polling
This is fairly normal. We submit jobs somehow, and we poll the filesystem to learn when each job is done.

This is a bit more convenient because we provide useful defaults for varies job-submission systems.
(We cannot do this generically because each system has a different way of "killing" a job early.)

```ini
[pypeflow]
pwatcher_type = fs_based
job_type = sge # lsf/pbs/slurm/torque/etc?
```
### File-system polling on your local machine
```ini
[pypeflow]
pwatcher_type = fs_based
job_type = local
```
This should be used before using `sge` etc, since it will test your workflow, independent of any job-submission problems.
It uses `&` to put simple processes into the background.

### File-system polling with flexible calls
If you do not like our `submit` and `kill` strings, you can provide your own in `[job.defaults]`.
Variables substitutions are the same as for the *blocking pwatcher* (above).
```ini
[pypeflow]
submit = qsub -S /bin/bash --special-flags -N ${JOB_NAME} "${JOB_SCRIPT}" 
kill = qdel -j ${JOB_NAME}
```
It's tricky. And we don't yet have a dry-run mode. But it lets you do whatever you want.

## Old-style config
In the past, you would specify overrides for each section.
```ini
[General]
job_queue = mydefaultqueue
sge_option_da = -pe smp 8 -q queueA
sge_option_la = -pe smp 2 -q queueA
sge_option_cns = -pe smp 8 -q queueA
sge_option_pda = -pe smp 8 -q queueB
sge_option_pla = -pe smp 2 -q queueB
sge_option_fc = -pe smp 24 -q queueB
```
Because we use Python ConfigParser, you could also do this:
```ini
[General]
job_queue = myqueue
sge_option_da = -pe smp 8 -q %(job_queue)
```
Those still work. They are substituted into your "submit" string as `${JOB_OPTS}`
if you do not provide `JOB_OPTS` yourself. But we recommend using the system above.

Why? Well, for one thing, the job needs to know how many processors were actually
reserved for it. Otherwise, it could use whatever it wants. So hard-coded numbers are not helpful.

Also, it is far more flexible. You can set your own submission string, and you can pass-along
whatever extra variables you need.

See also: https://github.com/PacificBiosciences/pypeFLOW/wiki/configuration