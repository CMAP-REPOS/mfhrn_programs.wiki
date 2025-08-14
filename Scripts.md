The scripts are separated into 2 folders, 1_travel and 2_freight. 

Scripts which defines classes/functions to be used by the rest of the scripts are kept in a folder called `modules`.

Scripts starting with **g** represent files which **generate** files which are on the path you're taking. For example, in 1_travel, g_hwy_files.py generates highway files, and g_transit_files.py generates transit files. 
 
Scripts starting with **m** represent files which **maintain** the input GDB. For example, in 1_travel, m_hwy_project_coding.py maintains the highway project coding table in the MHN by adding new data. As with anything in this repository, files in the input folder will not be modified directly. Instead, a copy of the GDB will be created in the output folder and updated there. Once you're happy with the changes, you can then make that new GDB the master GDB. 

Scripts starting with **u** represent files which are **utilities**. These are scripts which aren't directly involved in the generation path, and also aren't for maintaining the databases, but perform some other useful miscellaneous function. 