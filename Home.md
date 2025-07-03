Welcome to the mfhrn_programs wiki!

### Setup
1. Ensure you have ArcGIS installed on your computer. 
2. Clone this repository onto your computer, in your local disk. Do NOT clone it into a network drive as this will run very slowly!
3. Ensure you have access to a clean, up-to-date copy of the MHN, and put it in the `input` folder of this repository.

I personally use the environment arcgispro-py3 which comes installed with ArcGIS. 

### Usage
The concept of this repository is that it's an all-in-one place where you can do what you wish with the MHN, MRN, and MFN, but also easily process files for the freight or travel model. 

If you are here to generate files for modeling, read up on the [[Freight]] or [[Travel]] pages (depending on which model you want to get the files for). 

If you are here to maintain the geodatabases by updating them with recent data, or for other miscellaneous tasks, then either check out [[1_MHN]] (if you want to work with the MHN), [[2_MFN_Freight]] (if you want to work with the MFN), or [[3_MRN_Travel]] (if you want to work with the MRN). 

### File Structure 

```
analysis
images
input 
|-- years.csv
|-- MHN.gdb (not provided!) 
scripts 
`-- 1_MHN 
`-- 2_MFN_Freight 
`-- 3_MRN_Travel
```

- **analysis** - this folder contains Jupyter notebooks or R scripts for doing analysis on the datasets. It's not actively involved in running the program, but if you want to make charts or graphs with the data this is helpful. 
- **images** - this folder contains images which are shown in the README.md and the wiki.
- **[[input]]** - this folder contains data which the programs use as input. You MUST add a clean, up-to-date copy of the MHN into the input folder, and name it "MHN.gdb." 
- **[[scripts]]** - this folder contains scripts for running the programs. 
  - **[[1_MHN]]** - this contains scripts for processing the MHN. It's a fairly direct translation of Noel Peterson's GitHub repository [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs), except generating transit files is not done here (as the MRN is not involved in this step of the process).
  - **2_MFN_Freight** - this contains scripts for processing the MFN and outputting files for the freight model. The scripts here will depend on output from running the scripts in 1_MHN. For more information, go the [[Freight]] page. 
  - **3_MRN_Travel** - this contains scripts for processing the MRN and outputting files for the travel model. The scripts here will depend on output from running the scripts in 1_MHN. For more information, go to the [[Travel]] page. 

After running the scripts, a folder called "output" will be created automatically. This will contain the output for the scripts. 

No matter what you're doing, the MHN will be needed, and it's enough to run all the scripts in 1_MHN, but depending on whether you choose the freight path or the travel path, more input will be needed. 

**My goal is to make things so simple that unless you're planning on modifying my scripts, you don't need to know anything at all about them to use them.**