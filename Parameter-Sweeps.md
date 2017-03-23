
A *parameter sweep* is a set of related FRED jobs in which one or more
parameters are systematically varied, for example, changing the value of
a control measure to see its effect.

The steps for running parameter sweeps are:

1. Create a **baseline parameter set** that wil be shared by all jobs
2. Create a sweep **configuration file** that lists each parameter to be swept, along with its range of values
3. Generate a set of parameter files, one for each combination of the sweep parameter values.
4. Generate a set of FRED jobs, one for each of the parameter files
5. Run the jobs
6. Analyze the output.

The next sections show how to perform each of these steps.

### Baseline Parameter File

First create a file called, for example, `params.base` that contains
parameters that are fixed for all jobs in the parameter sweep. The
contents will depend on the purpose if the study. Here is an example:

```
% cat params.base

days = 100
fips = 42065
```

### Configuration File

Next create a file called, for example, `config`, that lists each
parameter to be swept, along with its range of values.

As an example, suppose we wish to vary the transmissibility associated
with the basic reproductive number R0, in order to to simulate a range
of epidemic sizes. We could use:

```
% cat config
##################################################
Baseline Parameter File: params.base
Sweep Parameters:
Name: INF.R0 Min: 1.0 Max: 2.5 Inc: 0.5 Format: %0.1f
##################################################
```

This specifies that INF.R0 (the transmissibility associated with the built-in influenza model INF) should be assigned the four values 1.0, 1.5, 2.0 and 2.5.

There can be as many sweep parameters as needed.  One job will be
created for each combination of values for all sweep parameters.

### Creating Parameter Files

A set of params files can be generated as follows:

```
% fred_make_params -f config
```

This command combines the items in `params.base` with the values for the sweep
parameters, and puts the resulting files in a directory called `PARAMDIR`. The suffix of each
param file includes the values of the sweep variables in that file.

```
% ls PARAMDIR
params.INF.R0=1.0
params.INF.R0=1.5
params.INF.R0=2.0
params.INF.R0=2.5

% cat PARAMDIR/params.INF.R0=2.5
fips = 42065
days = 100
INF.R0 = 2.5
```

### Sample Configuration File

You can get a sample config file as follows:

```
% fred_make_params -s > config.sample

% cat config.sample

################################################# 
# Sample fred_make_params config file
# Lines that starts with # are ignored.
#
Baseline Parameter File: params.base

Sweep Parameters:
# the following illustrates a loop using min, max and increment:
# name: R0 min: 1.0 max: 2.5 inc: 0.5  format: %0.1f
#
# the following uses a comma-separated list of values,
# which may be strings (with no spaces within each string)
# name: Weeks values: [0, 1, 2, 4, 6, 8]
#
# the following reads in a file of values, one per line
# name: test file: my_test_values.txt
#
name: INF.R0 min: 1.0 max: 2.5 inc: 0.5  format: %0.1f
name: fips values: [42003, 42065]
```

### Creating Task Files

The command `fred_make_tasks` creates a file called `tasks` with one
task for each parameter file in PARAMDIR. Each task is a script
consisting of a `fred_job` command along with some commands to set it up
and print log messages. The task scripts are placed into a directory
called `TASKDIR`.

For example:

```
% fred_make_tasks -n 10

% cat tasks
TASKDIR/task.INF.R0=1.0 > TASKDIR/task.INF.R0=1.0.out
TASKDIR/task.INF.R0=1.5 > TASKDIR/task.INF.R0=1.5.out
TASKDIR/task.INF.R0=2.0 > TASKDIR/task.INF.R0=2.0.out
TASKDIR/task.INF.R0=2.5 > TASKDIR/task.INF.R0=2.5.out

% cat TASKDIR/task.INF.R0=2.0
#!/bin/csh -f
echo -n "task.INF.R0=2.0 STARTED "
date
fred_delete -f -k INF.R0=2.0
fred_job -k INF.R0=2.0 -p PARAMDIR/params.INF.R0=2.0 -n 10  -m 1
if ( -e collect_task_data ) then
./collect_task_data INF.R0=2.0
endif
echo -n "task.INF.R0=2.0 FINISHED "
date
```

**Note:** The jobs created by `fred_make_tasks`are assigned keys consisting of the concatenation of the sweep parameter values used in that job. For example, in task.INF.R0=2.0 above, the key for the FRED job is "INF.R0=2.0". 

### Running the Tasks

The task file is executable, so to run the parameter sweep, we can use
the command line:

```
% tasks &
```

Any output is directed to the files ending in .out in the directory
`TASKDIR`.

### Results from a parameter sweep

When all the jobs are complete, we can use `fred_plot` to compare the
outputs of the jobs.

```
% fred_plot –v C –b -n -w -X 10 –t "Comparing Epidemics" -k INF.R0=1.0 -k INF.R0=1.5 -k INF.R0=2.0 -k INF.R0=2.5
```

[[images/plot-sweep.png]]

**Note:** The jobs created by `fred_make_tasks` are assigned keys consisting of the concatenation of the sweep parameter values used in that job. That is why the options in `fred_plot` specifies those keys to plot.  

----
