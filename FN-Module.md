The FN module refers to a_FN.py. This file contains the FreightNetwork class, which describes the attributes and methods for a FreightNetwork object.

## Attributes

7 attributes are defined. There are 7 final attributes which do not change.

### Final Attributes

1. **mfn_in_folder**: the absolute path to the `mfhrn_programs/input/3_MFN_Freight` folder. 
2. **mfn_in_gdb**: the absolute path to `mfhrn_programs/input/3_MFN_Freight/MFN.gdb`. 
3. **mhn_all_gdb**: the absolute path to `mfhrn_programs/output/1_MHN/MHN_all.gdb`.
4. **mfn_out_folder**: the absolute path to the `mfhrn_programs/output/3_MFN_Freight` folder. (The actual folder does not exist yet. This is just the path.)
5. **mfhn_all_gdb**: the absolute path to `mfhrn_programs/output/3_MFN_Freight/MFHN_all.gdb`. (The actual GDB does not exit yet. This is just the path.) 
6. **node_dict**: a dictionary of important nodes. 
7. **years_list** a list of the years that were passed into `years.csv` (located in the input folder).

## Methods

These are the building blocks for the rest of the scripts. There are 4 main methods (which are used in other scripts) and 8 helper methods (which are called by the main methods).

### Main Methods


### Helper Methods