This page is an update of [MHN Wiki Page](http://wiki.cmap.local/mediawiki/index.php/MHN).

![A diagram of the schema of the MHN](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/mhn_schema.png)

Rectangles with rounded corners indicate feature classes (located in the hwynet dataset), rectangles with sharp corners indicate tables, solid lines indicate relationship classes, and dashed lines indicate logical connections. 

|#|Name|Data Type|#|Name|Data Type|
|---|---|---|---|---|---|
|1|**hwynet_node**|Point FC|11|**parknride**|Table|
|2|**hwynet_link**|Line FC|12|**rel_hwyproj_to_coding**|Composite RC| 
|3|**hwyproj**|Line FC|13|**rel_arcs_to_hwyproj_coding**|Simple RC|
|4|**hwyproj_coding**|Table|14|**rel_bus_base_to_itin**|Composite RC|
|5|**bus_base**|Line FC|15|**rel_bus_current_to_itin**|Composite RC|
|6|**bus_current**|Line FC|16|**rel_bus_future_to_itin**|Composite RC|
|7|**bus_future**|Line FC|17|**rel_arcs_to_bus_base_itin**|Simple RC|
|8|**bus_base_itin**|Table|18|**rel_arcs_to_bus_current_itin**|Simple RC|
|9|**bus_current_itin**|Table|19|**rel_arcs_to_bus_future_itin**|Simple RC|
|10|**bus_future_itin**|Table|20|**rel_nodes_to_parknride**|Simple RC|

(FC = feature class, RC = relationship class)

We can think of the MHN in two layers. Layer 1 is the highway layer, and Layer 2 is the bus layer which is built on top of the highway layer. Logically, a road is a road no matter what, but a bus route is determined by the roads the bus can drive on. We want the schema to reflect this. 

- [[Highway Data]] 
    - `hwynet/hwynet_arc` and `hwynet/hwynet_node` determine the geometry 
    - `hwynet/hwyproj`, and `hwyproj_coding` determines the way the links will change
- [[Bus Data]] 
    - `hwynet/hwynet_arc` and `hwynet/hwynet_node` determine the geometry (same as above)
    - `bus_base`, `bus_current`, and `bus_future` are the bus runs 
    - `bus_base_itin`, `bus_current_itin`, and `bus_future_itin` are the bus runs fitted to the geometry 
    - `parknride` describes Pace/CTA park-n-ride locations 
- [[MHN Coding]] - elaboration on the meaning of the coding in the MHN
- [[MHN Analysis]] - additional analysis on the MHN