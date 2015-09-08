FRED provides several commands for retrieving data from FRED jobs. Note that all of these commands require a job **key**:

```
    fred_status -k key             -- print the status of job
    fred_log    -k key             -- print the last few lines of the log file
    fred_find   -k key             -- print the location of the job files
    fred_AR     -k key             -- print the final attack rate
    fred_R0     -k key             -- print the basic reproductive rate R0
    fred_peak   -k key             -- print the peak day and peak incidence 
    fred_csv    -k key             -- print a csv file with the FRED output variables
    fred_plot   -k key [options]   -- plot output from the given job (requires gnuplot)
```

The last two commands provide a wealth of detailed data from the FRED job.

### The fred_csv command

The `fred_csv` command prints a report giving the values of FRED output variables for each day of the simulation.  If the job included multiple runs, you will get the mean and standard deviation for each variable, for each day.
You can save this report to a file that can be opened using a spreadsheet program, e.g. Excel.

```
    fred_csv -k key [options] where options include:
             -k  key    -- the key for a FRED job (required)
             -v var     -- if set, the variable to be reported. (default: report all variables.)
             -r run     -- if set, report a specific run number. (default: report mean and std. dev. over all runs.)
```

**Examples**

- Collect the data from the job ex4 once it is completed:
```
    % fred_csv -k ex4 > ex4.csv
```
Try opening this file using Excel.

- Create a file with the data from a single run, for example, run 2:
```
    % fred_csv -k ex4 -r 2 > ex4_run2.csv
```

- Create a file with the time series for a single output variable, for example, the attack rate AR:
```
    % fred_csv -k ex4 -v AR > ex4_AR.csv
```
