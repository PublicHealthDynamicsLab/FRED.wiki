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

The last two commands provide access to a wealth of detailed data from the FRED job.

### The fred_csv command

The `fred_csv` command creates a comma-separated file giving the values of FRED output variables for each day of the simulation.  If the job included multiple runs, you will get the mean and standard deviation for each variable, for each day.

You can save the results to a file that can be opened using a spreadsheet program, e.g. Excel.

```
fred_csv -k key [options] where options include:
   -k key  -- the key for a FRED job (required)
   -v var  -- if set, the variable to be reported. (default: report all variables.)
   -r run  -- if set, report a specific run number. (default: report mean and std. dev. over all runs.)
```

**Examples**

_Collect the data from the job ex4 once it is completed:_
```
    % fred_csv -k ex4 > ex4.csv
    % open ex4.csv
```
The second command above will open the file using Excel.

_Create a file with the data from a single run, for example, run 2:_
```
    % fred_csv -k ex4 -r 2 > ex4_run2.csv
```

_Create a file with the time series for a single output variable, for example, the attack rate AR:_
```
    % fred_csv -k ex4 -v AR > ex4_AR.csv
```

### The fred_plot command

The `fred_plot` using gunplay to create plots from FRED jobs.  It uses `fred_csv` to obtain the data requested and then creates a gunplay script to plot the graph and optionally displays the result on the terminal.
 
Like most FRED commands, you can see the list of options by specifying "--help" or "-h" on the command line:

```
% fred_plot -h
usage: fred_plot -k key -v var [ options ], where options include:
       -a: show individual runs.
       -b: plot bar charts instead of curves.
       -d 0/1 : display the image file (default = 1).
       -e: include errorbars on plot.
       -f font : use the named font
       -F fontsize: specify font size
       -h: print this help message.
       -k key [ -k key ... ]: keys of jobs to plot
       -n: scale y-axis to show counts per <s> people.
       -o outfile: send output image to indicated file.
       -s <s> : scale factor for normalization
       -t title: Title to appear on plot.
       -v var [ -v var ... ]: variable to be plotted.
       -V : show available plottabel variables.
       -w: plot variables averaged over epi weeks.
       -x xmin: min value for x-axis.
       -X xmax: max value for x-axis.
       -y ymin: min value for y-axis.
       -Y ymax: max value for y-axis.
       --xtics <n>: put xtics every <n> units
       --xlabel <s>: label the x axis with "s"
       --ylabel <s>: label the y axis with "s"
       --year 1: show year in xtics
```