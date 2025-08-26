A diagram of the bus data schema is shown below. Arrows show relationships between data.

![A diagram showing the bus data relationships.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/bus_data.png)

## Nodes and Links

As a refresher:

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NOTE|
|---|---|---|---|---|---|---|
|1|**NODE**🔑 |LONG|   |   |NODE|Node ID|

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NOTE|
|---|---|---|---|---|---|---|---|
|1 & 2|ANODE & BNODE🔗|LONG|   |0|NODE|"From" and "To" node IDs|
|3|BASELINK|TEXT|1|0|BASELINK|Regular vs skeleton link|
|4|**ABB**🔑|TEXT|13|   |   |Link identifier (ANODE-BNODE-BASELINK)|