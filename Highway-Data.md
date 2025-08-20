A diagram of the highway data schema is shown below. Arrows show relationships between data. 

![A diagram showing the highway data relationships.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/highway_data.png)

## Nodes

The nodes are defined by their unique node ID. 

**For nodes, all of the fields are automatically calculated, and no manual updates should be made on this feature class!**

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NOTE|
|---|---|---|---|---|---|---|
|1|**NODE**🔑 |LONG|   |   |NODE|Node ID|
|2|POINT_X|DOUBLE|   |   |   |Generated x-coordinate|
|3|POINT_Y|DOUBLE|   |   |   |Generated y-coordinate|
|4|subzone17|LONG|   |   |SUBZONE|CMAP trip generation zone|
|5|zone17|LONG|    |    |ZONE|CMAP modeling zone|
|6|capzone17|LONG|    |    |CAPZONE|CMAP capacity zone|
|7|IMArea|SHORT|    |    |BINARY|Illinois Vehicle Inspection and Maintenance Program area flag|

## Links

The links get their ANODE and BNODE values from the node feature class. The links are defined by their unique ABB (calculated from ANODE-BNODE-BASELINK).

In the table below, AUTO refers to whether the field will automatically be calculated (Y = yes), and PROJ refers to whether the field has a corresponding field in the highway project coding table.

**All fields in this feature class have been set to non-nullable, except for PARKRES1, PARKRES2, and SRA.**

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|AUTO|PROJ|NOTE|
|---|---|---|---|---|---|---|---|---|
|1+2|ANODE & BNODE🔗 |LONG|   |0|NODE|Y|    |"From" & "To" node IDs|
|3|BASELINK|TEXT|1|0|BASELINK|    |Y|Regular vs skeleton link|
|4|**ABB**🔑 |TEXT|13|   |   |Y|Y|Link identifier|
|5|ROADNAME|TEXT|50|   |   |   |   |Name of road as string|
|6|DIRECTIONS|TEXT|1|0|DIRECTIONS|   |Y|Link directions flag|
|7+8|TYPE1 & 2|TEXT|2|0|VDF|   |Y|VDF flag|
|9+10|AMPM1 & 2|TEXT|1|0|AMPM|   |Y|AMPM restriction flag|
|11+12|POSTEDSPEED1 & 2|SHORT|   |0|POSITIVE|   |Y|Posted speed limit|
|13+14|THRULANES1 & 2|SHORT|   |0|POSITIVE|   |Y|# of lanes|
|15+16|THRULANEWIDTH1 & 2|SHORT|   |0|POSITIVE|   |Y|Width of lane in feet|
|17+18|PARKLANES1 & 2|SHORT|   |0|POSITIVE|   |Y|# of parking lanes|
|19+20|PARKRES1 & 2|TEXT|2|   |PARKRES|    |    |TOD parking restrictions|
|21|SIGIC|SHORT|    |0|BINARY|    |Y|Signal interconnect flag|
|22|CLTL|SHORT|    |0|BINARY|    |Y|Bi-directional continuous left turn flag|

## Projects

The projects are defined by their unique TIPID. 

## Project Coding

The project coding gets its TIPID values from the projects and its ABB values from the links. The project coding rows are defined by their unique TIPID - ABB combination. 