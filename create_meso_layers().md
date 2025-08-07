This method creates the link and node layers for the meso-scale freight highway network. 

**copy_meso_info()**

This copies the required feature classes from the MFN into a feature dataset called meso_info within the MFHN.gdb. 

**create_freight_node_fcs()**

1. This method merges the centroid nodes and logistic nodes into a feature class called special_nodes.
2. It then spatially joins the highway nodes (hwynode_all) to their corresponding mesozones (Meso_External_CMAP_merge) which creates a new feature class (hwynode_zone). If anything goes wrong in this part, it's written to `meso_join_errors.txt`. 

**subset_to_meso()**

For the years specified in `input_years.csv`, this method copies the highway links into a feature dataset called hwylinks_meso and subsets to the links which (1) exist in that year and (2) intersect with the override shapefile where USE = 1. 

**find_hanging_nodes()**