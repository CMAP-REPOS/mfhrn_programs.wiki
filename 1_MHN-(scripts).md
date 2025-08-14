The idea behind the scripts in this directory is that no matter what path you're taking, freight or travel, you have to process the MHN.gdb first and generate the highway files. So start here! All scripts in this folder only need the MHN to run. 

![Diagram of repository with highway highlighted.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/highway_process.png)

You can also think of this directory as a fairly direct translation of Noel Peterson's GitHub repository [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs), except generating transit files is not done here (as the MRN is not involved in this step of the process).

This folder contains the following scripts:

- `modules/HN.py` (the [[HN module]]) 
- `g_hwy_files.py` ([[Generate Highway Files]]) - generates highway files for modeling in EMME. 
- `m_hwy_project_coding.py` ([[Maintain Highway Project Coding]]) - modifies and maintains the highway project coding table.
- `u_export_future_hwys.py` (Utilities: [[Export Future Highways]]) - exports future highway networks. 