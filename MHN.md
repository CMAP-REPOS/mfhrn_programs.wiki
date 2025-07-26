If you don't know anything about the MHN, check out the [MHN Wiki Page](http://wiki.cmap.local/mediawiki/index.php/MHN). It's an excellent source to get started. 

We can think of the MHN in two layers. Layer 1 is the highway layer, and Layer 2 is the bus layer which is built on top of the highway layer. Logically, a road is a road no matter what, but a bus route is determined by the roads the bus can drive on. We want the schema to reflect this. 

- [[Highway Layer]] - only involves `hwynet/hwynet_arc`, `hwynet/hwynet_node`, `hwynet/hwyproj`, and `hwyproj_coding`. 
- [[Bus Layer]] 

Now, if you do know about the MHN, I will be elaborating a little bit about the highway network (hwynet) and the projects (hwyproj_coding). 

## Network 

The concept of the ArcGIS network is taken from graph theory. A graph consists of edges and nodes. There are two categories of graphs: directed and undirected. Intuitively, a transportation network is suited for a directed graph, ex. when you're driving down a road, you're driving a certain direction!

![A directed graph and its undirected representation](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/graph_example.png)

A directed graph is shown at the left of the figure. ANODE indicates the source node, and BNODE indicates the target node. The table below is the edge list of this graph. You can see that both edges 1->2 and 2->1 are stored. 

The undirected representation of that same graph is shown at the right of the figure. ANODE still indicates the source node, and BNODE still indicates the target node, but there is now a "DIRECTIONS" flag. The flag of 1 means it's one way from source to target, and the flag of 2 means it's both ways. The MHN links (hwynet_arc) basically follow this scheme, but with an additional flag of 3 which means that it's both ways but that some attribute differs between the directions (ex. a road with 3 lanes one way and 2 lanes the other). 

**NOTE: Occasionally in the MHN, there will be two links that have the same two endpoint nodes, and instead of coding it as 1 link with direction flag 2 or 3, it will be coded as 2 links each with direction flag 1, ex. US 41 / LAKE SHORE DR is separated into NB and SB arcs. Doing it like this causes the underlying undirected graph to be a multigraph. It isn't necessarily a cause for concern, but it should be minded.** 

## Projects

All highway links of the past, present, and future are saved in hwy_net. Each link is either in the state of 0 (a skeleton link) or 1 (a regular link). The traditional definition for skeleton links is that skeleton links "represent future roadway improvements" (according to the MHN wiki), but I will imagine skeleton links as being any link which does not currently exist. 

The base year is the year before any project is applied. All the regular links are stored with their base year attributes. 

The projects consist of an action code being applied to a base link. The project table is well maintained as long as the project hasn't been discontinued (completion year 9999). With my expanded definition of a skeleton link, we can represent the action codes as this: 

![A graphic describing the project action codes](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/action_codes.jpg)

- **Action Code 1: Modify** - a regular link becomes a regular link with different attributes. 
- **Action Code 2: Replace** - a skeleton link becomes a regular link.  
- **Action Code 3: Delete** - a regular link becomes a skeleton link. 
- **Action Code 4: Add** - a skeleton link becomes a regular link. 

If you think about the action codes like this, being applied to a number of links, then the **total number of links does not change**. Each link is either in a state of 0 or 1, and only the state changes. However, the state is only allowed to change once. For example, it can't go from a regular link to a skeleton link, then back to a regular link. 

In the project table, only regular links (ABB ending with 1) are allowed to have action codes 1 and 3 applied to them; conversely, action codes 1 and 3 are only allowed to be applied to regular links. Only skeleton links (ABB ending with 0) are allowed to have action codes 2 and 4 applied to them; conversely, action codes 2 and 4 are only allowed to be applied to skeleton links. 

Since any project can become discontinued, **projects are independent from each other**. The action code is reflected on how it will change the base link, and no project builds on information from another project. 

## 2 vs. 4

In the diagram, 2 and 4 both do the same thing, changing a skeleton link to a regular link. 

However, in the MHN wiki, 2 is defined as "replace" while 4 is defined as "add." 

> Action code 2 is used when new links replace an old link without any change in its attributes (such as when a new intersection is introduced into the network). This action code requires that replace_anode and replace_bnode are filled in; these represent the nodes of the link where the attributes will be drawn from.

> Action code 4 is applied to new links (skeleton links), which have no attributes except miles and directions.


Action code 2 is special, because while action codes 1, 3, and 4 only depend on 1 link, action code 2 involves 2 links. Action code takes the attributes of 1 link and applies them to another link, so there are a few situations to consider. For example, if action code 2 is being applied to link A, taking the attributes from link B: 

- Very often, link B would be deleted (action code 3), in the spirit of replacement. However, there are a few cases where B is not also deleted. 
- Link A has no way of knowing what happened to link B before. For example, if somebody intended to replace link B in its 2015 state, but a change was made to link B in 2017 and the replacement was applied in 2018, then link A would use these new attributes instead.  