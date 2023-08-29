# Running the pipeline #

To start the pipeline and see the different options, type:
```
concatabomination_pipeline_v4.1_parallel -h
```
This will print the following to screen:
```
OPTIONS:
        -i      <input file>    
                simplified nexus format with names of taxa in quotes
                
        -n      <number>                
                Which PerlEQ output to filter (table including non-informative sites = 2; or excluding them = 1) Default = 2

        -s      <number>                
                optional set to the First step of the pipline to run, default = 1
                
        -e      <number>                
                optional set to the Last step of the pipline to run, default = 12
                
        -f      <filtered|non-filtered> 
                "filtered" deletes potential taxonomic equivalents prior to concatabomination (Default). 
                "non-filtered" includes all taxa in concatabomination.
                
        -k      <TRUE|FALSE>                    
                keeptmp. Specifies whether to keep temporary files. By default set to FALSE.
                
        -b      <TRUE|FALSE>                    
                binary coding matrix. If set to "TRUE", assumes coding matrices only include "1", "0", "-" or "?". 
                Uses fast method to calculate compatibility. Default = "FALSE";
                
        -p      <number>                
                the number of processors to use at the compatibility step. Default = 1;
                Maximum processors detected on this system = $MAXPROC
        
        -h
                Displays this message
```

The usage is:
```
concatabomination_pipeline_v4_parallel -i <inputfile.nex> <options>
```

----

## Definition of the options: ##


` -i   <input file>`


This pipeline accepts input files in simple non-interleaved Nexus format (check the [**example file**](https://bitbucket.org/ksiuting/concatabomination/downloads/Gauthier_1986.coding.nex) "Gauthier_1986.coding.nex").


### Very important: the names of taxa need to be in quotes (') and in NEXUS FORMAT.



In order to illustrate the process, we will run a whole analysis from the start.

First, download the example file [**here**](https://bitbucket.org/ksiuting/concatabomination/downloads/Gauthier_1986.coding.nex).


Then follow the Usage commands like this (with the example file in non-interleaved Nexus format).


Usage: `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex`


` -n   <number>`

This commands specifies which table to filter from the PerlEQ software. PerlEQ gives 2 possible tables: 


* excluding non-informative sites =1


* including non-informative sites =2 (Default)


The choice for using either depends on the user and the type of dataset. For example, for Baum-Ragan coded matrices, there will be no uninformative sites, therefore you only have 1 type of table.


Usage:  `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex -n 2`


` -s <number>`

This command is optional and is to specify the step where to start running the pipeline. This is useful if there was a problem in the middle of running the analysis, then it can be started at different stages of it. The default is 1.


Usage:  `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex -s 1`


The different steps of the pipeline are outlined below:


  * Step 1: checks that all software dependancies are present.
  * Step 2: Introduces data and parameters
  * Step 3: Runs PerlTaxEQ
  * Step 4: Extracts a list from the output file of PerlTaxEQ
  * Step 5: Carries out a short-cut (if selected under the "-f filtered" option)
  * Step 6: Prepares list of taxa to be combined with its potential equivalents
  * Step 7: Calculates the compatibility score for the original file
  * Step 8 & 9: Creates "concatabomination" and then calculates the compatibility score in the new matrix.
  * Step 10: Generates a ranked list of taxonomic equivalent taxa that was tested with the compatibility approach in a file that ends in *.completelist.txt*.
  * Step 11: Creates the final combined list of taxonomic equivalents 
  * Step 12: Generates a file ending in *.sim.txt* that is readable in *Cytoscape*.


` -e   <number>`

This command is optional and is to specify the step where to last run the pipeline. By default is set to run to the last step of the pipeline (=12).


Usage:  `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex -e 12`
                

` -f   <filtered|non-filtered>`

This command is optional and it specifies if to use a short-cut which deletes *potential taxonomic equivalents* (as defined in [Wilkinson 1995](http://sysbio.oxfordjournals.org/content/44/4/501.short)) with categories *A*, *B* or *C* prior to the merging step ("filtered", set as default). 


If you wish to run the *concatabominations* in an exhaustive way, then type "non-filtered" (BEWARE: this option can be much slower than the default as it uses all possible combinations of taxa that are listed as potential equivalents).


Usage:    `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex -f filtered`

                
` -k  <TRUE|FALSE>`
                    
The "*keeptmp*" function specifies whether to keep temporary files output from the different steps of the pipeline.  "TRUE" will state to keep the *temp.* files; "FALSE" will state to delete the temp. files. Default is "FALSE". 


Usage: `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex -k TRUE`


` -b  <TRUE|FALSE>`
                   
This option is for running the analysis in a binary coding matrix (such as those used in *Baum-Ragan* coding scheme). If set to "TRUE", assumes coding matrices only include "1", "0", "-" or "?". "TRUE" will invoke a fast method to calculate *compatibility* (particularly useful for very large datasets). Default = "FALSE";


Usage: `concatabomination_pipeline_v4_parallel -i Gauthier_1986.coding.nex -b TRUE`
   
` -p  <number>`
                
This option will allow to run the compatibility step in parallel across multiple processors. By default is set to 1.


*IMPORTANT:* it is inadvisable to set up to use more processors than you have available, as there will be a huge performance decrease! 
        
` -h`

Displays the options menu.


### IMPORTANT NOTES:
 
   * If any of these options are not specified, then the Default value is set.
   * All these options can be set up combined, for example:

   `concatabomination_pipeline_v4_parallel -i inputfile.nex -s 4 -b TRUE -p 5`


----

## OUTPUT FILES: ##

The main output files will retain the name of the original input file, and have different terminations appended to the filename. From all these files, the ones in bold below are the ones you want to check the results and to run the network analysis of unstable taxa.

   * Inputfilename.abomlist.txt
   * Inputfilename.abomscores
   * Inputfilename.abomscores.uniq
   * **Inputfilename.completelist.txt**
   * Inputfilename.comprank2
   * Inputfilename.htm
   * Inputfilename.htm.list
   * Inputfilename.htm.list.1
   * Inputfilename.nex
   * **Inputfilename.taxonomicEqiv.sim.txt**

Using our example file, "Gauthier_1986.coding.nex", our 2 main result files are called "Gauthier_1986.coding.nex.completelist.txt" and "Gauthier_1986.coding.nex.taxonomicEqiv.sim.txt". 


An example of how these files look are [**here**](https://bitbucket.org/ksiuting/concatabomination/downloads).

The file with a summary of the most unstable taxa with the number of taxonomic equivalents they have is the one ending in "completelist.txt". This file has 4 columns: the first column contains the names of the taxa; the second column has the number of D* (taxonomic equivalents type D found with our new method); the third column has the number taxonomic equivalences types A,B,C and E combined; and the fourth column is the total number of taxonomic equivalents (i.e. adding column 2 + column 3). The results are ranked by the total number of taxonomic equivalents (column 4) because the highest number of taxonomic equivalents that a taxon has, the more unstable it will be.

For a thorough explanation of this, refer to our [**paper**](http://sysbio.oxfordjournals.org/content/64/1/137).

Another way to view the results is seeing them in a network way, which allows the user to understand how connected are the taxa between them, before performing a deletion. The visualisation of the taxa with their taxonomic equivalents as a network is, in our opinion, a good way for the user to understand how unstable are the taxa in their data set. To carry out this visualisation, you will need the result file that ends in "taxonomicEqiv.sim.txt". This file contains 3 columns: columns 1 and 3 contain the names of taxa that are linked by a type of taxonomic equivalence, specified in column 2. The network can be easily produced and viewed in Cytoscape using the file ending in "taxonomicEqiv.sim.txt" as is. We provide a full explanation of how to do this [here](https://bitbucket.org/ksiuting/concatabomination/downloads/CYTOSCAPE_TUTORIAL.pdf)
