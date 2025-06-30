Welcome to the mfhrn_programs wiki!

### Setup
1. Ensure you have ArcGIS installed on your computer. 
2. Clone this repository. 
3. Ensure you have access to a clean, up-to-date version of the MHN. 

I personally use the environment arcgispro-py3 which comes installed with ArcGIS. 

### Paths
The concept of this repository is that it's an all-in-one place where you can do what you wish with the MHN, MRN, and MFN, but also easily get processed files for the freight or travel model. If you want to get files for the freight model, choose the [[Freight]] path. If you want to get files for the travel model, choose the [[Travel]] path.  

### File Structure 

```
analysis
images
input 
|-- MHN.gdb (not provided!) 
scripts 
`-- 1_MHN 
    `-- MHN_modules 
`-- 2_MFN_Freight 
`-- 3_MRN_Travel
```

- **analysis** - this folder contains Jupyter notebooks or R scripts for doing analysis on the datasets. It's not actively involved in running the program. 
- **images** - this folder contains images which are shown in the README.md and the wiki.
- **input** - this folder contains data which the programs use as input. You MUST put your clean, up-to-date copy of the MHN into the input folder, and you name it "MHN.gdb." 
- **scripts** - this folder contains scripts for running the programs. 
  - **1_MHN** - this contains scripts for processing the MHN. It's a fairly direct translation of Noel Peterson's GitHub repository [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs), except the parts which process rail are not done here (as the MRN is not involved in this step of the process). This contains a subdirectory MHN_modules which contains Python classes/functions for processing the MHN. 
  - **2_MFN_Freight** - this contains scripts for processing the MFN and outputting files for the freight model. The scripts here will depend on output from running the scripts in 1_MHN. For more information, go the [[Freight]] page. 
  - **3_MRN_Travel** - this contains scripts for processing the MRN and outputting files for the travel model. The scripts here will depend on output from running the scripts in 1_MHN. For more information, go to the [[Travel]] page. 

After running the scripts, a folder called "output" will be created automatically. This will contain the output for the scripts. 

No matter what you're doing, the MHN will be needed, but depending on whether you choose the freight path or the travel path, more input will be needed. 