With this method, the integrity of the project table will be checked.

If a row is determined to be completely invalid, its "USE" field will be set to 0 (the default is 1). The "NOTES" field will also be populated with a small description of what went wrong. Otherwise, a fix will be suggested and the "NOTES" field will be populated with a small description of the fix. In the output folder, a text file called "base_project_table_warnings.txt" will be created that summarizes everything that went wrong. 

The method checks the table in 3 stages. The first is the Duplicate check, which determines that each row in the table can be uniquely identified by its TIPID-ABB combination. The second is the Individual Row check, which determines that each row does not contain invalid values. The third is the Row Combination check, which checks for combinations of rows which are not allowed. 

Note: the TOD field is so chaotic that I don't even know how to check it. :sob:

## Duplicate Check

- **Duplicate TIPID + ABB combinations are not allowed:** Each combination of TIPID + ABB must be unique, as a link is only allowed to be in single state after a project is applied. If there are duplicates, the USE field is set to 0 until the table is changed for it to be unique. 

## Individual Row Check

- **Certain fields should only have integer values:** due to ACTION_CODE, NEW_DIRECTIONS, NEW_TYPE1&2, NEW_AMPM1&2, and MODES being stored as TEXT fields in the table, there aren't technical restrictions on what can be written. However, logically, they must be able to be converted to a integer. 
- **Each TIPID must reference a project in the hwyproj table.**
- **Each ABB must reference an ABB in the hwynet/hwynet_arcs feature class.**
- **Rows must have values within a certain range:** see table at the end of the section. 
- **Skeleton links must have either action 2 or 4 applied to them:** conversely, regular links must have either action 1 or 3 applied to them.
- **REP_ANODE + REP_BNODE should only be filled in for ACTION_CODE =  2.**
- **Links with ACTION_CODE = 2 and 3 must have all 0s:** there cannot be unusable attribute values on replace links (ACTION_CODE = 2) or delete links (ACTION_CODE = 3). 
- **Links with ACTION_CODE = 1 cannot have all 0s:** If all the attributes are 0, then it isn't doing anything. 
- **If a skeleton link is replacing a regular link, that regular link must exist first:** ACTION_CODE 2 cannot be associated with missing or invalid replace node values. 

**Valid Attributes** 

| Field | Range |
|-------|---------------------------|
|ACTION_CODE | 1, 2, 3, 4|
|NEW_DIRECTIONS | 0, 1, 2, 3|
|NEW_TYPE1&2 | 0, 1, 2, 3, 4, 5, 6, 7, 8|
|NEW_AMPM1&2 | 0, 1, 2, 3, 4|
|NEW_POSTEDSPEED1&2 | geq 0|
|NEW_THRULANES1&2 | geq 0 |
|NEW_THRULANESWIDTH1&2 | geq 0|
|ADD_SIGIC| 0, 1|
|ADD_CLTL| -1, 0, 1|
|ADD_RRGRADECROSS| -1, 0, 1|
|NEW_TOLLDOLLARS| geq 0|
|NEW_MODES| 0, 1, 2, 3, 4, 5|




### If (ACTION = 4), then there are certain required attributes.

NEW_DIRECTIONS, NEW_TYPE1, NEW_AMPM1, NEW_THRULANES1, NEW_THRULANEWIDTH1, and NEW_MODES should always be filled in. NEW_TYPE1 will determine if NEW_POSTEDSPEED1 is needed. 

### If NEW_DIRECTIONS = 1 or 2, then there should not be unusable attributes.

If NEW_DIRECTIONS is equal to 1 or 2, then all "2" fields should be empty. This is true no matter if the action is 1 or 4. 

### If NEW_DIRECTIONS = 3, then there are required attributes.**

If NEW_DIRECTIONS is equal to 3, then all "2" fields should be filled (with NEW_TYPE2 determining if NEW_POSTEDSPEED2 is needed). This true no matter if the action is 1 or 4. 



**check for "1" which is not actually modifying the data / doing incorrect things like create negative coding**

**Missing required attributes on new links (ACTION = 4)** 

**If DIRECTIONS == 1 or 2, all of the '2' columns (e.g., 'THRULANES2', 'FEET2') should be empty (if 1 or 4)** 

If DIRECTIONS == 3, all of the '1' and '2' columns should be filled (if 4) #thankstim

If the directions flag is changing to 3, then all of the '2' columns should be filled in. -- > when updating the years you need to consider what happens if the directions flag is changing. 

## Row Combination Check 

CANNOT CAUSE DUPLICATES!!

is 2 really replacing the nodes? 

**1. Duplicate ANODE-BNODE coding within a single year (allowed but must be checked )**  
Esp 1+1 and 4+4 cannot conflict. 

**2. If a skeleton link is replacing a regular link, then that regular link MUST be deleted along with it.** 

For example: 

| ABB | ACTION_CODE | TIPID | REP_ABB | COMPLETION_YEAR |
|-----|-------------|-------|---------|-----------------|
| 0-1 | 2           | 5     | 0-2     | 2020            |
| 1-2 | 2           | 5     | 0-2     | 2020            |
| 0-2 | 3           | 5     |         | 2020            |

This is a simplified version of the project table (REP_ABB is shorthand REP_ANODE + REP_BNODE). You can see that since 0-2 is being replaced by 0-1 and 1-2 in TIPID 5 which is being completed in 2020, then 0-2 HAS to be deleted along with it. 

When I did my initial analysis, 165/168 (98%) of the data were like that. However, the other 3 (2%) were like this:

| ABB | ACTION_CODE | TIPID | REP_ABB | COMPLETION_YEAR |
|-----|-------------|-------|---------|-----------------|
| 0-1 | 2           | 5     | 0-2     | 2020            |
| 1-2 | 2           | 5     | 0-2     | 2020            |

There was no corresponding deletion. In this method I therefore add that deletion row if it wasn't already there, and note it in the output file base_project_table_notes.txt. This is really something that should be caught when highway projects are imported, because it is either a mistake or indicates that action code 4 would have been more appropriate. 

**3. action 2 --> should really be action 4**

the weird situation where... 1 + 2 + 3