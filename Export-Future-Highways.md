This page describes u_export_future_hwys.py, a utility to export future highway networks. To use this utility, run 

`[path-to-utility]` with an optional -s (subset) flag if you only want certain projects to be built. 

This utility is a translation of the [Export Future Network](https://github.com/CMAP-REPOS/mhn_programs/wiki/Export-Future-Network-%28Utilities%29-Tool) utility in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. It does NOT work with bus data. 

### Input

Ensure your input directory has this structure: 

```
input
|-- input_years.csv
`-- 1_travel
    `-- MHN.gdb
    |-- subset_hwy_projects.csv
```

You need a csv file called input_years.csv and a copy of the MHN as MHN.gdb. If you only want certain projects to be built, you need a csv file called subset_hwy_projects.csv. 

In templates, there is a template file called subset_hwy_projects_template.csv which you can just fill in. Put the TIPID-ABB combinations that you want built. You can put "all" in the ABB column as a shortcut to say "build everything in this project." 