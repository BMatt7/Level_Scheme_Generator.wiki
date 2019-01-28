Welcome to the Level_Scheme_Generator wiki!
/* How To Run //

# How To Run Level Scheme Generator

All the information for the code is input by the user in the run line, each part is indicated by a different set of characters, explained below:

The command to generate a level scheme has several options;

* `-l or --levels`: for the text file containing the levels
* `-t or -- transitions`: for the text file containing the transitions
* `-of or --outputfile`: for the output file for the Latex code
* `-max or --maxenergy`: for the maximum energy in the level scheme
* `-thicc or --thiccarrows`: which indicates whether thick or colored arrows should be used to indicate high intensity

## -l, -t, and -of

For these inputs simply add -l, -t or -of to the run line followed by the text file

Examples of how these files should be formatted can be found in the git repository

## -max

For this input simply add -max to the run line followed by the maximum energy of the level scheme

Note: This does not have to be precise, as this quantity is used to scale the height of the level scheme to the page
For example if the highest energy state is 1980 keV, 2000 would be a good choice

## -thicc

-thicc is an optional addition to the run line, without this the code will use colours for intensity

For this input simply add -thicc to the run line followed by the desired maximum thickness in mm

# Run Commands

Following this, the compile and run commands are show in the examples below:

Compile with: `g++ -std=c++11 -o <executable_name> Level_Scheme_Latex_Generator.C`
e.g `g++ -std=c++11 -o generate Level_Scheme_Latex_Generator.C`

Run with: `./<executable_name> -l <Levels_List_Data_Filename.txt> -t <Transitions_List_Data_Filename.txt> -max <Maximum Energy of Level Scheme> -of <Output_Filename.txt> -thicc <Desired Maximum Thickness>`

e.g `./generate -l Example_Levels.txt -t Example_Transitions.txt -max 2000.0 -of Example_Latex.txt -thicc 600`


## Additional Notes:
* Energy states in the Energy states file must be in increasing energy order
* Transitions can be in any order but will be placed in the order given, so will affect placing