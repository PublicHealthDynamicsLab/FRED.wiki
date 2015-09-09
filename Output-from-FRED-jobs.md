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

The following examples assume that we have already run a FRED job:

```
    % fred_job -k test -n 5 > test.out &
```

---

#### `fred_status`

`fred_status` prints to current status of the job:
```
% fred_status -k test
FINISHED Wed Sep  9 12:48:38 2015
```

---

#### `fred_log`

`fred_log` prints the last few lines of the log file:
```
% fred_log -k test
STARTED:  Wed Sep 9 12:48:32 2015
FINISHED: Wed Sep 9 12:48:38 2015
tail  LOG1:

day 99 report population took 0.000067 seconds
day 99 maxrss 79015936
day 99 finished Wed Sep  9 12:48:34 2015
DAY_TIMER day 99 took 0.000161 seconds


FRED simulation complete. Excluding initialization, 100 days took 0.290909 seconds
FRED finished Wed Sep  9 12:48:34 2015
FRED took 1.110621 seconds
```

---

#### `fred_find`

`fred_find` shows the location of the directory containing the data for the job:
```
% fred_find -k test
/Users/gref/FRED/RESULTS/JOB/6096
```

---

#### `fred_AR`

`fred_AR` print of the mean and standard deviation of the attack rate (percent infected) over all the runs:
```
% fred_AR -k test
49.498 0.37446
```

---

#### `fred_R0`

`fred_R0` print the mean and standard deviation of the observed R0:
```
% fred_R0 -k test
1.58 0.37683
```

---

#### `fred_peak`

`fred_peak` print of the mean and standard deviation for both the peak day and the daily incidence on the peak day:
```
% fred_peak -k test
22.20 1.79 1696.20 114.67
```

---

The following two commands provide access to a wealth of detailed data from the FRED job.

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

**Collect the data from the job once it is completed:**
```
    % fred_csv -k test > test.csv
    % open test.csv
```
The second command above will open the file using Excel.

**Create a file with the data from a single run, for example, run 2:**
```
    % fred_csv -k test -r 2 > test_run2.csv
```

**Create a file with the time series for a single output variable, for example, the attack rate AR:**
```
    % fred_csv -k test -v AR > test_AR.csv
```

---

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
#
# file: plot-C.plt
# created: Wed Sep  9 13:44:07 2015
#
# command line used to generate this file:
# fred_plot -k test -v C
#
set terminal pdf font 'Helvetica,12' linewidth 3 size 7,5
set title "FRED Simulation" font "Helvetica,16"
set output "plot-C.pdf"
set key at graph 0.96, graph 0.96 right
set grid
set xtics nomirror out 
set ytics out nomirror
set xrange [0:*]
set yrange [0:*]
set datafile separator ','
set xlabel "Days" offset 0,0.5
set ylabel "Individuals" offset 1.2,0
set bars 2.0 front
plot \
'-' using ($1):($9) title 'Incidence' with lines lt 1 lw 5, \

Day,WkDay,Date,Week,Year,Runs,N_mean,N_std,C_mean,C_std
0,Tue,2012-01-02,1,2012,5,45318,0,10,0
1,Wed,2012-01-03,1,2012,5,45318,0,1.8,2.16795
2,Thu,2012-01-04,1,2012,5,45318,0,6.8,2.28035
3,Fri,2012-01-05,1,2012,5,45318,0,10.4,4.61519
4,Sat,2012-01-06,1,2012,5,45318,0,8.2,3.96232
5,Sun,2012-01-07,2,2012,5,45318,0,9.2,4.71169
6,Mon,2012-01-08,2,2012,5,45318,0,20.2,12.73578
7,Tue,2012-01-09,2,2012,5,45318,0,30.8,19.40876
8,Wed,2012-01-10,2,2012,5,45318,0,56.6,37.30684
9,Thu,2012-01-11,2,2012,5,45318,0,98.2,68.43391
10,Fri,2012-01-12,2,2012,5,45318,0,161.8,117.15246
11,Sat,2012-01-13,2,2012,5,45318,0,105.4,74.2415
12,Sun,2012-01-14,3,2012,5,45318,0,126.8,88.08348
13,Mon,2012-01-15,3,2012,5,45318,0,294.4,197.22398
14,Tue,2012-01-16,3,2012,5,45318,0,387,251.46272
15,Wed,2012-01-17,3,2012,5,45318,0,553.4,323.68395
16,Thu,2012-01-18,3,2012,5,45318,0,794.4,428.12241
17,Fri,2012-01-19,3,2012,5,45318,0,1040.4,480.26378
18,Sat,2012-01-20,3,2012,5,45318,0,705,336.68977
19,Sun,2012-01-21,4,2012,5,45318,0,761.8,328.4162
20,Mon,2012-01-22,4,2012,5,45318,0,1355.6,423.85233
21,Tue,2012-01-23,4,2012,5,45318,0,1421.2,305.55311
22,Wed,2012-01-24,4,2012,5,45318,0,1507,181.76633
23,Thu,2012-01-25,4,2012,5,45318,0,1558.2,133.00075
24,Fri,2012-01-26,4,2012,5,45318,0,1553.2,176.02755
25,Sat,2012-01-27,4,2012,5,45318,0,1128.4,131.17279
26,Sun,2012-01-28,5,2012,5,45318,0,1063.2,149.05268
27,Mon,2012-01-29,5,2012,5,45318,0,1192.2,286.55663
28,Tue,2012-01-30,5,2012,5,45318,0,988.6,320.82908
29,Wed,2012-01-31,5,2012,5,45318,0,873.4,297.24451
30,Thu,2012-02-01,5,2012,5,45318,0,787.6,309.59377
31,Fri,2012-02-02,5,2012,5,45318,0,688,293.11005
32,Sat,2012-02-03,5,2012,5,45318,0,510.6,211.63365
33,Sun,2012-02-04,6,2012,5,45318,0,426.4,181.55523
34,Mon,2012-02-05,6,2012,5,45318,0,393.8,189.02963
35,Tue,2012-02-06,6,2012,5,45318,0,332,172.71508
36,Wed,2012-02-07,6,2012,5,45318,0,277,143.42245
37,Thu,2012-02-08,6,2012,5,45318,0,222.2,113.39841
38,Fri,2012-02-09,6,2012,5,45318,0,187.4,106.37105
39,Sat,2012-02-10,6,2012,5,45318,0,141.2,79.62223
40,Sun,2012-02-11,7,2012,5,45318,0,114.4,69.99143
41,Mon,2012-02-12,7,2012,5,45318,0,107.8,65.05152
42,Tue,2012-02-13,7,2012,5,45318,0,82.4,52.23792
43,Wed,2012-02-14,7,2012,5,45318,0,65.2,47.6676
44,Thu,2012-02-15,7,2012,5,45318,0,57.4,30.27871
45,Fri,2012-02-16,7,2012,5,45318,0,42.4,28.05887
46,Sat,2012-02-17,7,2012,5,45318,0,33.6,19.30803
47,Sun,2012-02-18,8,2012,5,45318,0,22,12.16553
48,Mon,2012-02-19,8,2012,5,45318,0,19.6,16.80179
49,Tue,2012-02-20,8,2012,5,45318,0,19.4,11.45862
50,Wed,2012-02-21,8,2012,5,45318,0,16,8.3666
51,Thu,2012-02-22,8,2012,5,45318,0,12.4,11.50217
52,Fri,2012-02-23,8,2012,5,45318,0,9.6,4.9295
53,Sat,2012-02-24,8,2012,5,45318,0,8.8,7.66159
54,Sun,2012-02-25,9,2012,5,45318,0,5.6,5.02991
55,Mon,2012-02-26,9,2012,5,45318,0,5.8,4.86826
56,Tue,2012-02-27,9,2012,5,45318,0,4.4,1.94936
57,Wed,2012-02-28,9,2012,5,45318,0,4.4,4.03733
58,Thu,2012-02-29,9,2012,5,45318,0,3,2.34521
59,Fri,2012-03-01,9,2012,5,45318,0,1.8,1.30384
60,Sat,2012-03-02,9,2012,5,45318,0,1.4,2.07364
61,Sun,2012-03-03,10,2012,5,45318,0,0.8,0.83666
62,Mon,2012-03-04,10,2012,5,45318,0,0.8,0.83666
63,Tue,2012-03-05,10,2012,5,45318,0,1.2,1.78885
64,Wed,2012-03-06,10,2012,5,45318,0,0.4,0.54772
65,Thu,2012-03-07,10,2012,5,45318,0,0.4,0.54772
66,Fri,2012-03-08,10,2012,5,45318,0,0.6,0.54772
67,Sat,2012-03-09,10,2012,5,45318,0,0,0
68,Sun,2012-03-10,11,2012,5,45318,0,0.2,0.44721
69,Mon,2012-03-11,11,2012,5,45318,0,0.2,0.44721
70,Tue,2012-03-12,11,2012,5,45318,0,0,0
71,Wed,2012-03-13,11,2012,5,45318,0,0,0
72,Thu,2012-03-14,11,2012,5,45318,0,0,0
73,Fri,2012-03-15,11,2012,5,45318,0,0,0
74,Sat,2012-03-16,11,2012,5,45318,0,0,0
75,Sun,2012-03-17,12,2012,5,45318,0,0,0
76,Mon,2012-03-18,12,2012,5,45318,0,0,0
77,Tue,2012-03-19,12,2012,5,45318,0,0,0
78,Wed,2012-03-20,12,2012,5,45318,0,0,0
79,Thu,2012-03-21,12,2012,5,45318,0,0,0
80,Fri,2012-03-22,12,2012,5,45318,0,0,0
81,Sat,2012-03-23,12,2012,5,45318,0,0,0
82,Sun,2012-03-24,13,2012,5,45318,0,0,0
83,Mon,2012-03-25,13,2012,5,45318,0,0,0
84,Tue,2012-03-26,13,2012,5,45318,0,0,0
85,Wed,2012-03-27,13,2012,5,45318,0,0,0
86,Thu,2012-03-28,13,2012,5,45318,0,0,0
87,Fri,2012-03-29,13,2012,5,45318,0,0,0
88,Sat,2012-03-30,13,2012,5,45318,0,0,0
89,Sun,2012-03-31,14,2012,5,45318,0,0,0
90,Mon,2012-04-01,14,2012,5,45318,0,0,0
91,Tue,2012-04-02,14,2012,5,45318,0,0,0
92,Wed,2012-04-03,14,2012,5,45318,0,0,0
93,Thu,2012-04-04,14,2012,5,45318,0,0,0
94,Fri,2012-04-05,14,2012,5,45318,0,0,0
95,Sat,2012-04-06,14,2012,5,45318,0,0,0
96,Sun,2012-04-07,15,2012,5,45318,0,0,0
97,Mon,2012-04-08,15,2012,5,45318,0,0,0
98,Tue,2012-04-09,15,2012,5,45318,0,0,0
99,Wed,2012-04-10,15,2012,5,45318,0,0,0
EOF

```