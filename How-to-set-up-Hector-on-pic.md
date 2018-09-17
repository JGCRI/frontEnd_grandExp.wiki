## How to build hector on PIC  

There might be multiple approaches to finish the job but below is the one worked for me. -- LY & KD
 
```sh
# log onto PIC

# load gcc and set environmental variables
$ module load gcc/5.2.0
$ export BOOSTROOT=/pic/projects/GCAM/GCAM-libraries/include
$ export BOOSTLIB=/pic/projects/GCAM/GCAM-libraries/lib/boost

# clone hector repository
$ git clone [hector_repository_url]

# start building
$ cd ./hector
# switch branch if you want
# $ git checkout dev_doeclim 
$ make hector 

# test run hector 
# VERY IMPORTANT: run hector from main directory or no output will be generated!
$ ./source/hector ./input/hector_rcp26.ini
```