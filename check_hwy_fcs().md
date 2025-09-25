Here, the base links and nodes will be checked, along with the project feature class. Errors will be written to a text file in the output folder called "base_feature_class_errors." If there are any errors at all, they will crash the program, so you HAVE to fix them. 

![A diagram showing what check_hwy_fcs() checks.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/check_hwy1.png)

## Primary Key Check

- **NODE IDs must be unique**- checks `hwynet\hwynet_node`. Nodes cannot share IDs. 
- **ANODE-BNODE combos must be unique**- checks `hwynet\hwynet_arc`. One link cannot have ABB ANODE-BNODE-0 and another link ABB ANODE-BNODE-1. A link must have a unique ANODE-BNODE combo, and it must be in only 1 state (regular or existing). 
- **TIPIDs must be unique** - checks `hwynet\hwyproj`. A TIPID must uniquely define a project.

At the end of this stage, if there are violations, the program will be crashed. 

## Individual Row Check

### Node Check 

- **Nodes must not be disconnected** - if a node does not appear as the ANODE or BNODE of any link, then it is disconnected. 

### Link Check

- **ANODE and BNODE must be present in the node feature class** - A link must have valid end nodes. 
- **ABB must be equal to ANODE-BNODE-BASELINK.**
- **Links which share two common nodes must have DIRECTIONS == 1**: if link i is ANODE-BNODE and link j is BNODE-ANODE, then both i and j must have DIRECTIONS == 1.

TODO: check for multipart links