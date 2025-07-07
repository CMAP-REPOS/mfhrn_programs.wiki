With this method, the integrity of the project table will be checked.

If a row is determined to be completely invalid, its "USE" field will be set to 0 (the default is 1). The "NOTES" field will also be populated with a small description of what went wrong. Otherwise, a fix will be suggested and the "NOTES" field will be populated with a small description of the fix. In the output folder, a text file called "base_project_table_warnings.txt" will be created that summarizes everything that went wrong. 

The method checks the table in 3 stages. The first is the Priority Key check, which determines that each row in the table can be uniquely identified by its TIPID-ABB combination. The second is the Row check, which determines that each row does not contain invalid values. The third is the Row Combination check, which checks that combinations of rows which are not allowed. 

Note: the TOD field is so chaotic that I don't even know how to check it. 

## Priority Key Check

### 1. Duplicate TIPID + ABB combinations are not allowed. 

Each combination of TIPID + ABB must be unique, as a link is only allowed to be in single state after a project is applied. If there are duplicates, the USE field is set to 0 until the table is changed for it to be unique. 

## Row Check

### 1. Each row must have all four required fields filled in. 

TIPID, ANODE, BNODE, and ACTION CODE. 

### 2. The ABB value in a row must start with its ANODE value plus its BNODE value 

### 3. Highway link coding must use available links.

Each row in the highway projects table must have ABB values which are present in the original table. 

### Incorrect action code applied to skeleton links

In the meantime, check that 1 + 3 are both applied to base link = 1 and 2 + 4 are both applied to base link = 0. 

### Duplicate ANODE-BNODE coding within a single project ( not allowed) 

tbh a primary key should just be set. 
### Duplicate ANODE-BNODE coding within a single year (allowed but must be checked ) 
Esp 1+1 and 4+4 cannot conflict. 
### Missing required attributes on new links (ACTION = 4)

### Links with 1 + 4 must have values within range... 

### Links with 2 + 3 must have all 0s

unusable attribute values on replace links (ACTION = 2)

### If a skeleton link is replacing a regular link, that regular link must exist first.

Missing or invalid replace node values. 

### If a skeleton link is replacing a regular link, then that regular link MUST be deleted along with it.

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

### action 2 --> should really be action 4

the weird situation where... 1 + 2 + 3

### If a skeleton link has action code 2 applied to it, then it should not already exist. 

That means the skeleton link cannot have been added (code 4) in a previous year.

### If a regular link changes to a skeleton link, then it cannot change back to a regular link. 

### check for "1" which is not actually modifying the data / doing incorrect things like create negative coding

### If DIRECTIONS == 1 or 2, all of the '2' columns (e.g., 'THRULANES2', 'FEET2') should be empty (if 1 or 4) 
If DIRECTIONS == 3, all of the '1' and '2' columns should be filled (if 4) #thankstim

If the directions flag is changing to 3, then all of the '2' columns should be filled in. (okay but actually the directions = 3 thing is kind of dumb...)-- > when updating the years you need to consider what happens if the directions flag is changing. 

### Changes which only apply to a certain time of day (TOD) will be considered separately. 
