A diagram of the highway data schema is shown below. Arrows show relationships between data. 

![A diagram showing the highway data relationships.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/highway_data.png)

**Nodes** 

The nodes are defined by their unique node ID. 

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NULL OK|CALCULATED|NOTE|
|---|---|---|---|---|---|---|---|---|
|1|NODE|LONG|||NODE|||Node ID|
|2|POINT_X|DOUBLE||||||


**Links**

The links get their ANODE and BNODE values from the node feature class. The links are defined by their unique ABB (calculated from ANODE-BNODE-BASELINK). 

**Projects**

The projects are defined by their unique TIPID. 

**Project Coding**

The project coding gets its TIPID values from the projects and its ABB values from the links. The project coding rows are defined by their unique TIPID - ABB combination. 