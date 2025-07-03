The scripts are separated into 3 folders: 1_MHN, 2_MFN_Freight, and 3_MRN_Travel. 

Scripts starting with **a** represent **a** module which defines classes/functions to be used by the rest of the scripts. 

Scripts starting with **g** represent files which **generate** files which are on the path you're taking. For example, in 1_MHN, g1_highway_files.py generates highway files, and g2_bus_files.py generates bus files. Since the bus files rely on the highway files, the 1 and 2 following the g represent the order that the files need to be run.
 
Scripts starting with **m** represent files which **modify** or **maintain** the input GDB. For example, in 1_MHN, m_future_bus_routes maintains the bus_future class in the MHN by adding new data. As with anything in this repository, files in the input folder will not be modified directly. Instead, a copy of the GDB will be created in the output folder and updated there. Once you're happy with the changes, you can then make that new GDB the master GDB. 

Scripts starting with **u** represent files which are **utilities**. These are scripts which aren't involved in the generation path, and also aren't for maintaining the databases, but perform some other useful miscellaneous function. 