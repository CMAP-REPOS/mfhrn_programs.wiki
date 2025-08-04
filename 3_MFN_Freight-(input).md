This folder contains input data related to the freight network

**You MUST put your copy of the MFN into this folder, and rename it MFN.gdb.**

### File Structure
```
3_MFN_Freight
`-- MFN.gdb
`-- override_meso
    |-- override_meso.cpg
    |-- override_meso.dbf
    |-- override_meso.prj
    |-- override_meso.sbn
    |-- override_meso.sbx
    |-- override_meso.shp
    |-- override_meso.shp.xml
    |-- override_meso.shx
```

- `override_meso` - a shapefile which is created by [[Make Meso Override]]. It is necessary as the MESO field is not well maintained.