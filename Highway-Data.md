A diagram of the highway data schema is shown below. Arrows show relationships between data. 

![A diagram showing the highway data relationships.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/highway_data.png)

**Nodes** 

The nodes are defined by their unique node ID. 

In the table below, NULL refers to whether null values are allowed (Y = yes), and AUTO refers to whether the field will automatically be calculated (Y = yes). For nodes, all of the fields are automatically calculated, and no manual updates should be made on this feature class!

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NULL|AUTO|NOTE|
|---|---|---|---|---|---|---|---|---|
|1|NODE🔑 |LONG|   |   |NODE|Y|Y|Node ID|
|2|POINT_X|DOUBLE|   |   |   |Y|Y|Generated x-coordinate|
|3|POINT_Y|DOUBLE|   |   |   |Y|Y|Generated y-coordinate|
|4|subzone17|LONG|   |   |SUBZONE|Y|Y|CMAP trip generation zone|
|5|zone17|LONG|    |    |ZONE|Y|Y|CMAP modeling zone|
|6|capzone17|LONG|    |    |CAPZONE|Y|Y|CMAP capacity zone|
|7|IMArea|SHORT|    |    |BINARY|Y|Y|Illinois Vehicle Inspection and Maintenance Program area flag|

**Links**

The links get their ANODE and BNODE values from the node feature class. The links are defined by their unique ABB (calculated from ANODE-BNODE-BASELINK).

In the table below, NULL refers to whether null values are allowed (Y = yes), AUTO refers to whether the field will automatically be calculated (Y = yes), and PROJ refers to whether the field is able to be updated by the highway project coding table.

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NULL|AUTO|PROJ|NOTE|
|---|---|---|---|---|---|---|---|---|---|
|1 & 2|A & BNODE🔗 |LONG|   |   |NODE|    |Y|    |    |
|3|BASELINK|TEXT|1|0|BASELINK|    |    |    |    |


**Projects**

The projects are defined by their unique TIPID. 

**Project Coding**

The project coding gets its TIPID values from the projects and its ABB values from the links. The project coding rows are defined by their unique TIPID - ABB combination. 