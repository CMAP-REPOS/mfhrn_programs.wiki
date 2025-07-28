This folder contains input data related to the highway and bus network. 

**You MUST put your copy of the MHN into this folder, and rename it MHN.gdb.**

### File Structure
```
1_MHN
|-- MHN.gdb*
`-- import_hwy_projects.csv 
`-- subset_hwy_projects.csv
```

The * indicates that you must have this to run the scripts no matter what. 

- `import_hwy_projects.csv` - only necessary for m_highway_projects.py 
- `subset_hwy_projects.csv` - only necessary if you're running u_export_future_networks.py with the -s flag 