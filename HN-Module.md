The HN module refers to a1_HN.py. This file contains the HighwayNetwork class, which describes the attributes and methods for a HighwayNetwork object. 

### Attributes

14 attributes are defined. There are 8 final attributes which do not change, and 6 which get updated by the methods. 

#### Final 

- **in_GDB**: a path to MHN.gdb 
- **hwyproj_df**: a dataframe containing a table of the highway projects merged with their completion years. 

So like if you make an HighwayNetwork object called HN, `HN.in_GDB` will give you the path to the MHN gdb and `HN.hwyproj_df` will give you the project dataframe. 

### Methods

- generate_base_year(): makes a copy of the GDB in the output directory with the relationships removed. 
- [[clean_base_project_table()]]: gets the base project table in a good shape. See the method page for more information. 
- [[hwy_forward_one_year()]]: moves the highway base year up one year. See the method page for more information. 