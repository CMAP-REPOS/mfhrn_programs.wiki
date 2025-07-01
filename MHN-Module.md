The MHN module refers to a_MHN.py. This file contains the MasterHighwayNetwork class, which describes the attributes and methods for a MasterHighwayNetwork object. 

### Attributes

Some of the attributes include the following:

- **in_GDB**: a path to MHN.gdb 
- **hwyproj_df**: a dataframe containing a table of the highway projects merged with their completion years. 

So like if you make an MasterHighwayNetwork object called MHN, `MHN.in_GDB` will give you the path to the MHN gdb and `MHN.hwyproj_df` will give you the project dataframe. These attributes are really just for ease of access and I won't list all of them. 

### Methods

- generate_base_year(): makes a copy of the GDB in the output directory with the relationships removed. 
- [[clean_base_project_table()]]: gets the base project table in a good shape. See the method page for more information. 
- [[hwy_forward_one_year(current_year)]]: moves the highway base year up one year. See the method page for more information. 