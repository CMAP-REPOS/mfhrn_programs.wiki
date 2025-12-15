This page describes 3_create_bus_layers.py, which creates bus layers for different scenarios. To use this tool, run

`python [path-to-tool]`.

This script is a translation of the first half of the [Generate Transit Files](https://github.com/CMAP-REPOS/mhn_programs/wiki/Generate-Transit-Files-Tool) tool in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. 

## Input

**Note: Before you run this tool, you MUST have already have run the [[Export Future Highways]] tool, so that your output folder already contains MHN_all.gdb.** 

```
input
|-- input_years.csv
`-- 1_travel
    `-- MHN.gdb
output
`-- 1_travel
    `-- MHN_all.gdb
```

