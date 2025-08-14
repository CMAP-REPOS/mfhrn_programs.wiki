This folder contains input data related to the highway and bus network. 

**You MUST put your copy of the MHN into this folder, and rename it MHN.gdb.**

### File Structure
```
1_travel
`-- MHN.gdb
|-- import_hwy_project_coding.xlsx
|-- subset_hwy_projects.csv
```

You MUST have MHN.gdb to run the scripts no matter what. 

- `import_hwy_project_coding.xlsx` - only necessary for m_highway_projects.py 
- `subset_hwy_projects.csv` - only necessary for running u_export_future_networks.py or g_highway_files.py with the -s flag 