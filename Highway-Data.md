A diagram of the highway data schema is shown below. Arrows show relationships between data. 

![A diagram showing the highway data relationships.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/highway_data.png)

## Nodes

The nodes are defined by their unique node ID. 

**For nodes, all of the fields are automatically calculated by the [[Maintain Highway Geometry]] tool, and no manual updates should be made on this feature class!**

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

In the table below, PROJ refers to whether the field has a corresponding field in the highway project coding table.

**ANODE, BNODE, ABB, MILES, BEARING and TOLLTYPE are calculated automatically by the [[Maintain Highway Geometry]] tool. Do not manually update!**

**PARKRES1, PARKRES2, and SRA allow null values. Every other field is non-nullable.**

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|PROJ|NOTE|
|---|---|---|---|---|---|---|---|
|1|ANODE🔗 |LONG|   |0|NODE|   |"From" node ID|
|2|BNODE🔗 |LONG|   |0|NODE|   |"To" node IDs|
|3|BASELINK|TEXT|1|0|BASELINK|Y|Regular vs skeleton link|
|4|**ABB**🔑 |TEXT|13|   |   |Y|Link identifier|
|5|ROADNAME|TEXT|50|   |   |   |Name of road as string|
|6|DIRECTIONS|TEXT|1|0|DIRECTIONS|Y|Link directions flag|
|7|TYPE1|TEXT|2|0|VDF|Y|Volume displacement function flag 1|
|8|TYPE2|TEXT|2|0|VDF|Y|Volume displacement function flag 2|
|9|AMPM1|TEXT|1|0|AMPM|Y|AMPM restriction flag 1|
|10|AMPM2|TEXT|1|0|AMPM|Y|AMPM restriction flag 2|
|11|POSTEDSPEED1|SHORT|   |0|POSITIVE|Y|Posted speed limit 1|
|12|POSTEDSPEED2|SHORT|   |0|POSITIVE|Y|Posted speed limit 2|
|13|THRULANES1|SHORT|   |0|POSITIVE|Y|# of driving lanes 1|
|14|THRULANES2|SHORT|   |0|POSITIVE|Y|# of driving lanes 2|
|15|THRULANEWIDTH1|SHORT|   |0|POSITIVE|Y|Width of lane (feet) 1|
|16|THRULANEWIDTH2|SHORT|   |0|POSITIVE|Y|Width of lane (feet) 2|
|17|PARKLANES1|SHORT|   |0|POSITIVE|Y|# of parking lanes 1|
|18|PARKLANES2|SHORT|   |0|POSITIVE|Y|# of parking lanes 2|
|19|PARKRES1|TEXT|2|   |PARKRES|    |TOD parking restrictions 1|
|20|PARKRES2|TEXT|2|   |PARKRES|    |TOD parking restrictions 2|
|21|SIGIC|SHORT|    |0|BINARY|Y|Signal interconnect flag|
|22|CLTL|SHORT|    |0|BINARY|Y|Bi-directional continuous left turn flag|
|23|RRGRADECROSS|SHORT|    |0|BINARY|Y|At-grade railroad crossing flag|
|24|TOLLSYS|SHORT|    |0|BINARY|    |Current/future toll system link flag|
|25|TOLLDOLLARS|TEXT|255|0|    |Y| Toll amount in dollars|
|26|MODES|TEXT|3|0|MODES|Y|Modes permitted on link|
|27|NHSIC|SHORT|    |0|BINARY|    |National Highway System intermodal connector flag|
|28|SRA|TEXT|6|    |SRA|    |Strategic Regional Arterial system route code|
|29|CHIBLVD|SHORT|    |0|BINARY|    |Chicago boulevard system flag|
|30|TRUCKRTE|TEXT|1|0|TRUCKRTE|    |Truck route code|
|31|TRUCKRES_UPDATED|TEXT|8|    |    |    |Date of last modes update (YYMMDD)|
|32|VCLEARANCE|SHORT|    |0|VCLEARANCE|    |Overhead clearance (inches), 999 = ? above 162|
|33|MILES|DOUBLE|    |0|    |    |Link length in miles|
|34|BEARING|TEXT|3|X|BEARING|    |Simple bearing of link in from-to direction|
|35|MESO|SHORT|    |0|BINARY|    |Meso-scale freight highway network flag|
|36|TOLLTYPE|TEXT|1|0|TOLLTYPE|    |Fixed-cost vs distance-based toll|

## Projects

The projects are defined by their unique TIPID. 

## Project Coding

The project coding gets its TIPID values from the projects and its ABB values from the links. The project coding rows are defined by their unique TIPID - ABB combination. 

**ABB is automatically calculated by the [[Maintain Highway Project Coding]] tool. Do not manually update!**

**All fields are non-nullable.**

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NOTE|
|---|---|---|---|---|---|---|
|1|**TIPID**🔑|TEXT|10|    |    |TIP project ID (without hyphens or leading 0s)|
|2|ACTION_CODE|TEXT|1|   |ACTION|CMAP action code|
|3|NEW_DIRECTIONS|TEXT|1|0|DIRECTIONS|New directions flag| 
|4|NEW_TYPE1|TEXT|2|0|VDF|New type 1 flag|
|5|NEW_TYPE2|TEXT|2|0|VDF|New type 2 flag|
|6|NEW_AMPM1|TEXT|1|0|AMPM|New AMPM 1 flag|
|7|NEW_AMPM2|TEXT|1|0|AMPM|New AMPM 2 flag|
|8|NEW_POSTEDSPEED1|SHORT|    |0|POSITIVE|New posted speed limit 1|
|9|NEW_POSTEDSPEED2|SHORT|    |0|POSITIVE|New posted speed limit 2|
|10|NEW_THRULANES1|SHORT|    |0|POSITIVE|New # of driving lanes 1|
|11|NEW_THRULANES2|SHORT|    |0|POSITIVE|New # of driving lanes 2|
|12|NEW_THRULANEWIDTH1|SHORT|    |0|POSITIVE|New width of lane (feet) 1|
|13|NEW_THRULANEWIDTH2|SHORT|    |0|POSITIVE|New width of lane (feet) 1|