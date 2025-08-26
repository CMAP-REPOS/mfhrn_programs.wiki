A diagram of the bus data schema is shown below. Arrows show relationships between data.

![A diagram showing the bus data relationships.](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/bus_data.png)

## Nodes and Links

As a refresher, the primary key🔑 for nodes is **NODE**, while the primary key🔑 for links is **ABB**. See [[Highway Data]] for more information.

## Bus Runs (Polyline Feature Classes)

There are 3 bus run feature classes- base, present, and future. The bus runs are defined by their CMAP unique bus run ID (Mode + 5-digit number, starting at 00000 for base, 50000 for current, and 99000 for future).

**The fields in the following table are present for all 3 bus run feature classes.**

|#|NAME|TYPE|LENGTH|DEFAULT|DOMAIN|NOTE|
|---|---|---|---|---|---|---|
|1|TRANSIT_LINE🔑 |TEXT|6|    |    |CMAP unique bus run ID|
|2|DESCRIPTION|TEXT|255|    |    |Format - ROUTE_ID LONGNAME: DIRECTION TO TERMINAL|
|3|MODE|TEXT|1|    |BUSMODE|Bus mode code|
|4|VEHICLE_TYPE|TEXT|2|    |CTVEH|Bus vehicle type code|
