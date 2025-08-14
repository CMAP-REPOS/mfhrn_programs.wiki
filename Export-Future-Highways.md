This page describes u_export_future_hwys.py, a utility to export future highway networks. To use this utility, run 

`[path-to-utility]` with an optional -s (subset) flag if you only want certain projects to be built. 

This utility is a translation of the [Export Future Network](https://github.com/CMAP-REPOS/mhn_programs/wiki/Export-Future-Network-%28Utilities%29-Tool) utility in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. It does NOT work with bus data. 

### Input

```
input
|-- input_years.csv
`-- 1_travel
    `-- MHN.gdb
    |-- subset_hwy_projects.csv
```

You need a csv file called input_years.csv and a copy of the MHN as MHN.gdb. If you only want certain projects to be built, you need a csv file called subset_hwy_projects.csv. 

In templates, there is a template file called subset_hwy_projects_template.csv which you can just fill in. Put the TIPID-ABB combinations that you want built. You can put "all" in the ABB column as a shortcut to say "build everything in this project." 

### Function

The idea behind this utility is that you can generate as many future networks as you want. If you just want 2020, you can just put 2020 in the years csv. If you want 2020 and 2025, then you can put both in the years csv. And so on.  

This script imports the HN module. The way it uses the methods is shown below: 

![The path this script takes through the HN module. ](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/hn_path2.png)

### Output

```
output
`-- 1_travel
    `-- MHN_{base}.gdb
    `-- MHN_{year1}.gdb
    `-- MHN_{year2}.gdb
    *
    *
    *
    `-- MHN_all.gdb
    |-- base_feature_class_errors.txt
    |-- base_project_table_errors.txt
    |-- base_project_table_errors.xlsx
```

1. The script outputs a new geodatabase called MHN_{base}.gdb. For example, if the base year is 2015, then it will be called MHN_2015.gdb.
2. The script outputs the file base_feature_class_errors.txt if there were issues with the base feature classes.
3. The script outputs the files base_project_table_errors.txt and base_project_table_errors.xlsx - the text file contains a summary of errors and warnings, and the excel file contains the rows with errors where USE has been set to 0.
4. The script outputs a new geodatabase called MHN_{year}.gdb for every year in input_years that's greater than the base year. For example, if input_years had 2020 and 2025, then there would be MHN_2020.gdb and MHN_2025.gdb. As indicated by the name, the network has been built to the year in the geodatabase. 
5. All the useful information in the other geodatabases is combined into MHN_all.gdb. 