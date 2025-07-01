With this method, the integrity of the project table will be checked. There are 3 rules at this stage: 

1. If a skeleton link is replacing a regular link, then that regular link MUST be deleted along with it. For example: 

| ABB | ACTION_CODE | TIPID | REP_ABB | COMPLETION_YEAR |
|-----|-------------|-------|---------|-----------------|
| 0-1 | 2           | 5     | 0-2     | 2020            |
| 1-2 | 2           | 5     | 0-2     | 2020            |
| 0-2 | 3           | 5     |         | 2020            |

2. If a skeleton link has action code 2 applied to it, then it should not already exist. That means the skeleton link cannot have been added (code 4) in a previous year.

Changes which only apply to a certain time of day (TOD) will be considered separately. 