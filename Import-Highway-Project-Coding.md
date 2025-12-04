This page describes import_hwyproj_coding.py, which imports highway project coding and checks its validity. To use this tool, run

`[path-to-tool]`.

This script is a translation of the [Import Highway Projects](https://github.com/CMAP-REPOS/mhn_programs/wiki/Import-Highway-Projects-Tool) tool in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. 

## Input

Ensure your input directory has this structure:

```
input
|-- input_years.csv
`-- 1_travel
    `-- MHN.gdb
    |-- import_hwyproj_coding.xlsx
```

You need a csv file called input_years.csv to specify the scenario years and a copy of the MHN as MHN.gdb. (While the scenario years are not logically relevant here, it is required for the code to work.)

If you just want to check the validity of the project table, you do not need import_hwyproj_coding.xlsx. However, if you do want to import new project coding, you must have an excel file called import_hwyproj_coding.xlsx. There are 28 required columns in this excel file, and in the templates directory, there is a template file called import_hwyproj_coding_template.xlsx which you can just fill in. 

The column "remove" indicates rows to be dropped from the project table. Set remove = Y if you want to remove that row. 

## Function

There are 3 major steps in the script.

1. The feature classes (nodes, links, and projects) are checked for errors. If there are any errors with the feature classes, then the program will be crashed.
2. If there is new project coding to import, the project coding will be imported. 

 LALALA

3. askfdlsk