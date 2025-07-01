If you don't know anything about the MHN, check out the [MHN Wiki Page](http://wiki.cmap.local/mediawiki/index.php/MHN). It's an excellent source to get started. 

Now, if you do know about the MHN, I will be elaborating a little bit about the highway network (hwynet) and the projects (hwyproj_coding). 

### Network 

The concept of the ArcGIS network is taken from graph theory. A graph consists of edges and nodes. There are two categories of graphs: directed and undirected. Intuitively, a transportation network is suited for a directed graph, ex. when you're driving down a road, you're driving a certain direction!

![A directed graph and its undirected representation](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/graph_example.png)

A directed graph is shown at the left of the figure. ANODE indicates the source node, and BNODE indicates the target node. The table below is the edge list of this graph. You can see that both edges 1->2 and 2->1 are stored. 

The undirected representation of that same graph is shown at the right of the figure. ANODE still indicates the source node, and BNODE still indicates the target node, but there is now a "DIRECTIONS" flag. The flag of 1 means it's one way from source to target, and the flag of 2 means it's both ways. The MHN links (hwynet_arc) basically follow this scheme, but with an additional flag of 3 which means that it's both ways but that some attribute differs between the directions (ex. a road with 3 lanes one way and 2 lanes the other). 

**NOTE: Occasionally in the MHN, there will be two links that have the same two endpoint nodes, and instead of coding it as 1 link with direction flag 2 or 3, it will be coded as 2 links each with direction flag 1, ex. US 41 / LAKE SHORE DR is separated into NB and SB arcs. Doing it like this causes the underlying undirected graph to be a multigraph. It isn't necessarily a cause for concern, but it should be minded.** 

### Projects

All highway links of the past, present, and future are saved in hwy_net. Each link is either in the state of 0 (a skeleton link) or 1 (a regular link). The traditional definition for skeleton links is that skeleton links "represent future roadway improvements" (according to the MHN wiki), but I will imagine skeleton links as being any link which does not currently exist. 

The base year is the year before any project is applied. All the regular links are stored with their base year attributes. 

The projects consist of an action code being applied to a link. The project table is well maintained as long as the project hasn't been discontinued (completion year 9999). With my expanded definition of a skeleton link, we can represent the action codes as this: 

![A graphic describing the project action codes](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/action_codes.jpg)

- **Action Code 1: Modify** - a regular link becomes a regular link with different attributes. 
- **Action Code 2: Replace** - will be explained more in depth below. 
- **Action Code 3: Delete** - a regular link becomes a skeleton link. 
- **Action Code 4: Add** - a skeleton link becomes a regular link. 

If you think about the action codes like this, being applied to a number of links, then the **total number of links does not change**. Each link is either in a state of 0 or 1, and only the state changes. 

Action code 2 is special, because two things are happening. In the diagram above, links B and C have action code 2 applied to them; this means that they go from skeleton to regular links, but they get their attributes from link A. However, link A has action code 3 applied to it, since it goes from a regular link to a skeleton link. 

In the project table, only regular links (ABB ending with 1) are allowed to have action codes 1 and 3 applied to them; conversely, action codes 1 and 3 are only allowed to be applied to regular links. Only skeleton links (ABB ending with 0) are allowed to have action codes 2 and 4 applied to them; conversely, action codes 2 and 4 are only allowed to be applied to skeleton links. 

Because of that, since action code 2 does not allow attribute changes, if you're doing something like adding a new lane AND creating an intersection, then action code 1 would be applied to the regular link first to modify it before it's replaced. 

Also, since action code 1 cannot be applied to skeleton links, skeleton links are updated with action code 4. For example, if you are adding a new lane in year 2027, and then changing the mode in 2030, you'd have to code both of these actions as 4. However, once the new lane is added in 2027, it's no longer a skeleton link, which means that changing the mode in 2030 should be coded as 1 instead.

Now that we understand the rules and restrictions, let's consider special situations. 

<details> 
<summary>The project table will be checked for these things in the code.</summary>
<br>
<ul>
<li>Any link should only be replaced once.</li>
<li>Any link should only be deleted once. </li>
<li>If a skeleton link is replacing a regular link, then that regular link MUST be deleted along with it.</li>
<li>If a skeleton link has action code 2 applied to it, then it MUST have a regular link that it gets its attributes from. That means the regular link it replaces cannot have been deleted (code 3) in a previous year. </li>
<li>If a skeleton link has action code 2 applied to it, then it should not already exist. That means the skeleton link cannot have been added (code 4) in a previous year. </li>
</ul>
</details>

Changes which only apply to a certain time of day (TOD) will be considered separately. 