This page describes u_export_future_networks.py, a utility to export future highway networks. To use this utility, run 

`[path-to-utility]` with an optional -s (subset) flag if you only want certain projects to be built. 

This utility is a translation of the [Export Future Network](https://github.com/CMAP-REPOS/mhn_programs/wiki/Export-Future-Network-%28Utilities%29-Tool) utility in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. It does NOT work with bus data. 

### Input

```
input
|-- input_years.csv
`-- 1_MHN
    `-- MHN.gdb
    |-- subset_hwy_projects.csv
```

### Function

The idea behind this utility is that you can generate as many future networks as you want. If you just want 2020, you can just put 2020 in the years csv. If you want 2020 and 2025, then you can put both in the years csv. And so on.  