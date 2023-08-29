
You need a unix-based system (**Mac OS X** or **Linux**). You will also need to have **perl** installed.
Type in  `perl -v`  in the command line (or in a *Terminal* window in Mac) to find out the version you have. If you don't have perl you can get it [here](http://www.perl.org/get.html).

### 1) Pipeline Installation: ###

In **Unix/Linux** Operating systems, go to the directory where the newly downloaded file is and just type:

```
  tar -xvzf concatabomination-pipeline-v4.1-parallel.tgz
  cd concatabomination-pipeline-v4.1-parallel
  sh make.sh
```

For **Mac OS X**, do the following:

i) Open a *Terminal* window. Make sure a directory called "*bin*" exists in your home directory. To check this, type:
```
  ls ~/bin/
```

ii) If it doesn't exist, then create it:
```
  mkdir ~/bin/
```
iii) Add the bin directory to your path in the *Terminal* window. This is done by typing the following:
```
  echo "export PATH=$PATH:~/bin" >> ~/.bashrc
```

*Note:* make sure that you have put the ">>" (2 ">" signs together), as this will append this command in your *.bashrc file*.

iv) Reopen a new *Terminal* window or type `bash` in the command line to activate the path you just created to the bin directory.

v) Go to the directory where the newly downloaded file is. Now install by typing:
```
  tar -xvzf concatabomination-pipeline-v4.1-parallel.tgz
  cd concatabomination-pipeline-v4.1-parallel
  sh make.sh
```


**FOR VISUALISING THE RESULTS IN A NETWORK**

For visualisation of instability of taxa, you will need **[Cytoscape](http://www.cytoscape.org/download.html)**.

Download version 2.8.3, the latest of the 2.x Series, for your corresponding Operating System (this version is requested because the tutorial is written to use this version of *Cytoscape*). If you are familiarised with *Cytoscape*, then give it a go with a newer version.

Follow the tutorial [CYTOSCAPE_TUTORIAL.pdf](https://github.com/agalychnica/concatabomination/files/12470009/CYTOSCAPE_TUTORIAL.pdf) on how to open and visualise the result file in *Cytoscape 2.8.3*.

----

### 2) Testing the installation: ###

Once finished with the installation, test it with one of the attached test-datasets (which should be in the same folder as the "concatabomination_pipeline_v4.1_parallel"):
For example, try the file Gauthier 1986 dataset. Type:

```
  concatabomination_pipeline_v4.1_parallel -i Gauthier_1986.coding.nex
```
The screen will print the following:
```
  Running concatabomination pipeline, starting at step 1 and ending at step 12
  starting Step 3
  starting Step 4
  starting Step 5
  starting Step 6 (needed for steps 8 onwards)
  starting Step 7 (needed for steps 8 onwards)
  starting Steps 8 & 9
  starting Step 10
  starting Step 11
  starting Step 12
```
And produce several output files. If you had no error messages, now you are ready to go!!

**IMPORTANT:** Don't forget that you need your input files to be in simple non-interleaved Nexus format, like the example files.

