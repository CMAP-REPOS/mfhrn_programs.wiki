This method reads the project coding from `import_hwy_project_coding.xlsx` and imports them into the project coding table. 

This method checks for three things:
 
1. Each row must have all four required fields filled in: TIPID, ANODE, BNODE, and ACTION CODE.
2. ANODE-BNODE must correspond to a valid link in the highway network (so that ABB can be calculated). 
3. Each row must be uniquely identifiable by its TIPID-ABB combination. 

If any of the rows fail, the program will be crashed. Offending rows will be written to `import_project_coding_errors.csv`. Any other problems will get caught by check_hwy_project_table() afterwards.



