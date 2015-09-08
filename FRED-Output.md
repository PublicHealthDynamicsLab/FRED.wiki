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
