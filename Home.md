Welcome to the mfhrn_programs wiki!

### Setup
1. Ensure you have ArcGIS installed on your computer. (I have a Basic license.) 
2. Clone this repository onto your computer, in your local disk. Do NOT clone it into a network drive as this will run very slowly!
3. Ensure you have access to a clean, up-to-date copy of the MHN, and put it in the `input` folder of this repository.

I personally use the environment arcgispro-py3 which comes installed with ArcGIS. 

### Usage
The concept of this repository is that it reimagines mhn_programs (the original repository for processing the MHN) in a modern way which also acknowledges its role in freight and travel modeling. Essentially, this repository is designed to be the first step in a process which could later involve the MFN and MRN in later steps. 

### File Structure 

```
images
input 
|-- years.csv
|-- MHN.gdb (not provided!) 
scripts 
`-- 1_MHN 
`-- 2_MFN_Freight 
`-- 3_MRN_Travel
```

- **images** - this folder contains images which are shown in the README.md and the wiki.
- **[[input]]** - this folder contains data which the programs use as input. You MUST add a clean, up-to-date copy of the MHN into the input folder, and name it "MHN.gdb." 
- **[[scripts]]** - this folder contains scripts for running the programs. 
  - **[[1_MHN]]** - this contains scripts for processing the MHN. 
  - **[[2_MFN_Freight]]** - this contains scripts for processing the MFN and outputting files for the freight model. The scripts here will depend on output from running the scripts in 1_MHN. For more information, go the [[Freight]] page. 
  - **[[3_MRN_Travel]]** - this contains scripts for processing the MRN and outputting files for the travel model. The scripts here will depend on output from running the scripts in 1_MHN. For more information, go to the [[Travel]] page. 

After running the scripts, a folder called "output" will be created automatically. This will contain the output for the scripts. 

No matter what you're doing, the MHN will be needed, and it's enough to run all the scripts in 1_MHN, but depending on whether you choose the freight path or the travel path, more input will be needed. 

**My goal is to make things so simple that unless you're planning on modifying my scripts, you don't need to know anything at all about them to use them.**