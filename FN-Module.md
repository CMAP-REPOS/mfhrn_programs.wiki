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

1. **[[generate_mfhn()]]** - copies MHN_all.gdb in the highway output folder to MFHN_all.gdb in the freight output folder. 
2. **[[check_mfn_fcs()]]** - checks the feature classes in the MFN for data integrity. 
3. **[[create_override_meso()]]** - creates a spatial override file to select for meso links. 
4. **[[create_meso_layers()]]** - creates link and node layers for the meso freight highway network. 

### Helper Methods

1. **copy_gdb_safe()** - copies a GDB in a safe way (because arcpy's Copy occasionally crashes on me.) 
2. **copy_meso_info()** - copies meso feature classes from the input MFN into MFHN_all.gdb.
3. **create_freight_node_fcs()** - creates feature classes of special centroid/logistic nodes and highway nodes joined to the mesozones. 
4. **subset_to_meso()** - subsets highway links to those involved in the meso-scale freight network.  
5. **create_meso_graph()** - creates a networkx graph from the meso links. 
6. **find_hanging_nodes()** - finds nodes in the meso links which are disconnected from the main network and marks disconnected links. 
7. **connect_special_nodes()** - connects the special centroid/logistic nodes to the rest of the meso network. 
8. **create_final_networks()** - creates the final node and link layers. 