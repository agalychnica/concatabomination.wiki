# F. A. Q. 

This section will contain answers to common questions found in the installation or running of the program. We hope to populate it more as we get more queries from the users.

### 1) What if I want to install in a folder different than the ~/bin ?

It's possible. What you need to do is, before installing, change the path set in line 2 of the *"make.sh"* file:
```
export DESTINATION_PATH=~/bin/;
```
and replace the "~/bin/" part for your new path and directory. 

Secondly, change the definition of the PATH for each of tools used in the pipeline, by editing lines 7-10 in the pipeline script (i.e. concatabomination_pipeline_v4.1_parallel):

```
export COMPASSPATH=~/bin;
export PERLEQPATH=~/bin;
export CONCATABOMBPATH=~/bin/;
export PINCOMPPATH=~/bin/;
```

Then run the installation as stated in the installation instructions webpage.

### 2) I have a new mac and the installation doesn't work. 

   1. Make sure developer tools are installed in your mac. These can be obtained at the appstore for free.
   2. Then, make sure a directory called "bin" exists in your home directory. If not, then create it.
   3. Add the bin directory to your path in the terminal window. This is done by typing this command in the *Terminal*:
```
echo "export PATH=$PATH:~/bin" >> ~/.bashrc
```

**NOTE:** make sure that you have put the ">>" (2 ">" signs together), as this will append this command in your *.bashrc file*.


### 3) Everything installed no problem, but the program doesn't run just by typing its name.

Make sure that the path to the ~/bin directory is set up. This is done by typing this command in the *Terminal*:
```
echo "export PATH=$PATH:~/bin" >> ~/.bashrc
```
**NOTE:** make sure that you have put the ">>" (2 ">" signs together), as this will append this command in your *.bashrc file*.