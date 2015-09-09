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

#### `fred_csv`

The `fred_csv` command creates a comma-separated file giving the values of FRED output variables for each day of the simulation.  If the job included multiple runs, you will get the mean and standard deviation for each variable, for each day.

You can save the results to a file that can be opened using a spreadsheet program, e.g. Excel.

```
fred_csv -k key [options] where options include:
   -k key  -- the key for a FRED job (required)
   -v var  -- if set, the variable to be reported. (default: report all variables.)
   -r run  -- if set, report a specific run number. (default: report mean and std. dev. over all runs.)
```

**Examples**

First run some FRED simulations if you have not already done so:

```
    % fred_job -k test -n 5 > test.out &
```

_Collect the data from the job once it is completed:_
```
    % fred_csv -k test > test.csv
    % open test.csv
```
The second command above will open the file using Excel.

_Create a file with the data from a single run, for example, run 2:_
```
    % fred_csv -k test -r 2 > test_run2.csv
```

_Create a file with the time series for a single output variable, for example, the attack rate AR:_
```
    % fred_csv -k test -v AR > test_AR.csv
```

#### `fred_plot`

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
       --png 1: create PNG output file; otherwise create PDF file (the default)
       --xtics <n>: put xtics every <n> units
       --xlabel <s>: label the x axis with "s"
       --ylabel <s>: label the y axis with "s"
       --year 1: show year in xtics
```

**Examples**

**Create a plot of the attack rate AR:**
```
% fred_plot -k test -v AR
```
[[images/plotAR.png]]

---

**Change the title:**
```
% fred_plot -k test -v AR -t "Influenza in Punxsutawney"
```
[[images/plot-AR.png]]
---

**Plot several variable at once:**
```
% fred_plot -k test -v S -v E -v I -v R -t "Influenza in Punxsutawney"
```
[[images/plot-S-E-I-R.png]]
---

**Plot weekly incidence with errorbars:**
```
% fred_plot -k test -v C -w -t "Influenza in Punxsutawney" -e
```
[[images/plot-C.png]]
---

**Normalize the incidence per 100,000 and use bar charts:**
```
% fred_plot -k test -v C -t "Influenza in Punxsutawney" -n -b -w
```
[[images/plot-C2.png]]
---


**Change the tic marks on x-axis to year-epiweek format:**
```
% fred_plot -k test -v C -t "Influenza in Punxsutawney" -n -b -w --year 1
```
[[images/plot-C3.png]]
---

**Use option "-a" to see individual runs:**
``` 
% fred_plot -k test -v C -a
```
[[images/plot-C-a.png]]

Note: the thick line shows the mean value for each day.

---

#### Editing the gnuplot files

`fred_plot` prints the name of the gnuplot source file and the image (pdf) file.
You can edit the gnuplot source file to change plot styles as needed.
All the data from the FRED job needed is included within the gnuplot file.

```
% fred_plot -k test -v C
fred_plot: source_file = plot-C.plt  image_file = plot-C.pdf

% cat plot-C.plt

#!/usr/local/bin/gnuplot
# file: plot-C.plt
# created: Tue Oct 21 09:26:47 2014
# command line used to generate this file:
# fred_plot -k ex4 -v C
set terminal pdf font 'Helvetica,12' linewidth 3 size 7,5
set title "FRED Simulation" font "Helvetica,16"
set output "plot-C.pdf"
...
plot \
'-' using ($1):($9) title 'Incidence' with lines lt 1 lw 5
Day,WkDay,Date,Week,Year,Runs,N_mean,N_std,C_mean,C_std
0,Mon,2012-01-02,1,2012,10,45318,0,10,0
1,Tue,2012-01-03,1,2012,10,45318,0,3.7,2.35938
2,Wed,2012-01-04,1,2012,10,45318,0,7.8,5.20256
3,Thu,2012-01-05,1,2012,10,45318,0,16.4,7.94705
...

```


[[images/measles-42065-0.80.mp4]]