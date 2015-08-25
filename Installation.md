Installation
--------------

**NOTE:** In the context of a command, **%** refers to a system prompt and
is not part of the typed command.


Extracting the FRED tar file will create a directory called FRED in the 
current directory:

  ``% tar -xvzf FRED-archive.tgz``
  
  ``x FRED/Makefile``
  
  ``x FRED/LICENSE``
  
  ``...``

Environment Variables
~~~~~~~~~~~~~~~~~~~~~~~
Set the environmental variable ``FRED_HOME`` to the location of the top-level 
FRED directory, for example:

  ``% setenv FRED_HOME $HOME/FRED``

FRED includes a directory ``$FRED_HOME/bin`` that contains supporting scripts, 
so it is recommended that you add the bin directory to your runtime path, e.g.,
 
  ``% setenv PATH "${FRED_HOME}/bin:$PATH"``

In the following, ``/path/to/FRED`` gives the path to the FRED top-level directory. e.g. 
``$HOME/FRED`` if you installed FRED in your home directory.

It will be convenient to add the following lines to your .profile if using 
bash or similar shell:

  ``FRED_HOME=/path/to/FRED``
   
  ``PATH=$FRED_HOME/bin:$PATH``
  

If using csh, add the following lines to your ``.cshrc`` file:

  ``setenv FRED_HOME /path/to/FRED``
   
  ``setenv PATH "${FRED_HOME}/bin:$PATH"``


The environmental variables ``FRED_GNUPLOT`` and ``FRED_DISPLAY_PNG`` are optional, 
and if set, enable scripts that can create and display curves associated with FRED 
output. Set the environmental variable ``FRED_GNUPLOT`` to the location of the 
gnuplot executable, if it is installed on your machine. For example,
 
  ``setenv FRED_GNUPLOT /usr/local/bin/gnuplot``
 
Set the environmental variable ``FRED_DISPLAY_PNG`` to the location of the 
executable that displays a PNG file on the terminal, if one is installed 
on your machine.  The following example is for OS X:
 
  ``setenv FRED_DISPLAY_PNG /usr/bin/open``

For Cygwin, you might try:

  ``setenv FRED_GNUPLOT /usr/bin/gnuplot``
  
  ``setenv FRED_DISPLAY_PNG /usr/bin/display``

Also for Cygwin, to be able to use ImageMagick for displaying figures, 
you have to use the shell within the Xwindow by using the following command

  ``% startxwin``



FRED Directory Structure
~~~~~~~~~~~~~~~~~~~~~~~~~
The following subdirectories are under **$FRED_HOME**:

**bin/** : contains run-time scripts to manage FRED experiments.  The FRED 
executable is also copied here.
 
**doc/** : FRED documentation files.
 
**input_files/** : Contains the default parameters file **params.default** 
and example input files for various features.  **These files should not 
be changed by the user.**  If you want to modify these files, copy them 
to a new working directory and edit them as desired.  Then add parameters 
to your working **params** file to point to the new input files.  See **params.
default** for examples.
 
**population/** : Contains synthetic population files for different regions.
 
**src/** : Contains all of the sources files for FRED.

**tests/**: FRED regression tests.


Compiling FRED
-------------------------------------

Once you have set your environmental variables as described above, 
go to the FRED directory and compile the system:

  ``% cd $FRED_HOME``
  
  ``% make``
 
This should result in the creation of an executable file called FRED 
in the ``$FRED_HOME/bin`` directory.
 
To check your installation of FRED, run the regression test script.  
If there are no error messages, your installation is complete.  
A successful test looks something like this:
 
  ``% rt``

  ``FRED regression test: base``

  ``run 1 ... run 2 ...``

  ``comparing results ...``

  ``cmp OUT.TEST/out1.txt OUT.RT/out1.txt``

  ``cmp OUT.TEST/out2.txt OUT.RT/out2.txt``

  ``cmp OUT.TEST/infections1.txt OUT.RT/infections1.txt``

  ``cmp OUT.TEST/infections2.txt OUT.RT/infections2.txt``

  ``regression test finished.``


If you get error messages or reports about difference among the files, 
please contact us for assistance.
**NOTE:** FRED's regression test is not compatible with computers with a 
a 32-bit architecture. Regression test runs may not be identical. However, 
FRED results will still be valid. 
