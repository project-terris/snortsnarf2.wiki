Below is a list of the command line arguments used in snortsnarf2. They are seperated by Implemented and Unimplemented sections, so as to both outline and specify the parameters available and their planned implementation within the same document.

# Implemented Arguments

# Unimplemented Arguments

| Argument      | Usage         
| ------------- |:-------------:|
| col 3 is      | right-aligned |
| col 2 is      | centered      |
| zebra stripes | are neat      |

`--DEBUG` :<br>
Enables debug mode in snortsnarf2. Used for debug handling and verbose console output

`--BENCHMARK` :<br> 
Enables benchmark mode in snortsnarf2. Including this flag will enable metrics for measuring performance of snortsnarf2 on your system

`-d <directory>` :<br>
Set the directory the html data will be generated to. If not included, the default directory `www` will be created at the project root storing the output

`-a <directory>` :<br>
Set the directory of the alert file to be read in and parsed by snortsnarf2. This parameter is used to determine if snortsnarf2 is parsing specifically an alert file. Combining this with parameters for reading in SQL data or other sources may cause unexpected results
