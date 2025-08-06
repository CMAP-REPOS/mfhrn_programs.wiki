This page describes u_create_override_meso.py, a script which creates a spatial override file to select for meso links. To use this script, run `[path-to-script]`.

### Input

```
input
`-- input_years.csv
output
`-- 1_MHN
    `-- MHN_all.gdb
```

To run this script, you must have already run u_export_future_networks.py from the 1_MHN folder. Make sure you are happy with your results. 

### Function


### Output

```
output
`-- 3_MFN_Freight
    `-- MFHN_all.gdb 
    `-- override_meso (shapefile)
    |-- override_file_creation_errors.txt
```

1. The script copies 1_MHN/MHN_all.gdb into 3_MFN_Freight/MFHN_all.gdb. Any more data manipulation for freight is done in this gdb. 
2. The script creates the shapefile override_meso (which contains override_meso.shp along with other necessary files). This can then be moved into the input folder. 
3. The script creates an error file, override_file_creation_errors.txt, where the shapefile fails to select for meso links or wrongly selects for non-meso links. 