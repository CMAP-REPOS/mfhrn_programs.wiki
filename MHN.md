This page is an update of [MHN Wiki Page](http://wiki.cmap.local/mediawiki/index.php/MHN). The diagram from that page shows the schema of the MHN. 

![A diagram of the schema of the MHN](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/mhn_schema.png)

We can think of the MHN in two layers. Layer 1 is the highway layer, and Layer 2 is the bus layer which is built on top of the highway layer. Logically, a road is a road no matter what, but a bus route is determined by the roads the bus can drive on. We want the schema to reflect this. 

- [[Highway Data]] - only involves `hwynet/hwynet_arc`, `hwynet/hwynet_node`, `hwynet/hwyproj`, and `hwyproj_coding`. 
- [[Bus Data]] - only involves `hwynet/hwynet_arc`, `hwynet/hwynet_node`, `bus_x` (3), `bus_x_itin` (3), and `park_n_ride`.
- [[MHN Coding]] - elaboration on the meaning of the coding in the MHN
- [[MHN Analysis]] - additional analysis on the MHN