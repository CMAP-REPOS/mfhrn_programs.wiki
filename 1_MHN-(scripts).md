The idea behind the scripts in this directory is that no matter what path you're taking, freight or travel, you have to process the MHN.gdb first and generate the highway files. So start here! All scripts in this folder only need the MHN to run. 

![Diagram of repository with highway highlighted.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/highway_process.png)

You can also think of this directory as a fairly direct translation of Noel Peterson's GitHub repository [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs), except generating transit files is not done here (as the MRN is not involved in this step of the process).

This folder contains the following scripts:

- `a_HN.py` (the [[HN module]]) 
- `g_highway_files.py` ([[Generate Highway Files]]) - generates highway files for modeling in EMME. 
- `m_highway_projects.py` ([[Maintain Highway Projects]]) - modifies and maintains the highway project table, `hwyproj_coding`.
- `u_export_future_networks.py` (Utilities: [[Export Future Networks]]) - exports future highway networks. 