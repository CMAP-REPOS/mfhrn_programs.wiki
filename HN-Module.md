The HN module refers to a1_HN.py. This file contains the HighwayNetwork class, which describes the attributes and methods for a HighwayNetwork object. 

### Attributes

14 attributes are defined. There are 8 final attributes which do not change, and 6 which get updated by the methods. 

**Final Attributes** 

1. in_folder: the absolute path to the mfhrn_programs/input folder. 
2. in_gdb: the path to mfhrn_programs/input/MHN.gdb. 
3. years_list: a list of the years specified in the years csv. 

### Methods

- generate_base_year(): makes a copy of the GDB in the output directory with the relationships removed. 
- [[clean_base_project_table()]]: gets the base project table in a good shape. See the method page for more information. 
- [[hwy_forward_one_year()]]: moves the highway base year up one year. See the method page for more information. 