Welcome to the mfhrn_programs wiki!

### Setup
1. Ensure you have ArcGIS installed on your computer. 
2. Clone this repository. 
3. Ensure you have access to a clean, up-to-date version of the MHN. 

I personally use the environment arcgispro-py3 which comes installed with ArcGIS. 

### File Structure 

```
analysis
images
input 
|-- MHN.gdb (not provided!) 
scripts 
`-- 1_MHN 
    `-- modules 
`-- 2_Freight 
`-- 3_Travel
```

- **analysis** - this folder contains Jupyter notebooks or R scripts for doing analysis on the datasets. It's not actively involved in running the program. 
- **images** - this folder contains images which are shown in the README.md and the wiki.
- **input** - this folder contains data which the programs use as input. You MUST put your clean, up-to-date copy of the MHN into the input folder, and you name it "MHN.gdb." 
- **scripts** - this folder contains scripts for running the programs. 
  - 1_MHN- this contains files for processing the MHN. It's a fairly direct translation of Noel Peterson's GitHub repository mhn_programs, except the parts which process rail. 
 