This page describes m_highway_projects.py, a script which modifies and maintains the highway project coding table. To use this script, run

`[path-to-script]` with an optional -f flag if you want it to be the final version. 

### Input

```
Input
`-- 1_MHN
    `-- MHN.gdb
    |-- import_hwy_project_coding.xlsx
```

To run this script, you must have a copy of the MHN.gdb and an excel file called import_hwy_project_coding.xlsx. The excel file will contain the project coding which will be imported. 

The excel file must have 25 columns: tipid, anode, bnode, action, directions, type1, type2, ampm1, ampm2, speed1, speed2, lanes1, lanes2, feet1, feet2, parklanes1, parklanes2, sigic, cltl, rr_grade_sep, tolldollars, modes, tod, rep_anode, rep_bnode. It's alright if it has extra columns on top of that, but those 25 must be included. 

In templates, there is a template file called import_hwy_project_coding_template.xlsx which you can just fill in. 

### Function

The script imports the new highway project coding into the output MHN gdb and then checks for the integrity. If the final flag -f is called, the output gdb will be cleaned up and finalized so that you have a brand new updated MHN. 

### Output 

```
Output
`-- 1_MHN
    `-- MHN_{base}.gdb
    |-- base_project_table_errors.txt
    |-- base_project_table_errors.csv
    |-- import_project_coding_errors.csv
```

1. The script outputs a new geodatabase called MHN_{base}.gdb. For example, if the base year is 2015, then it will be called MHN_2015.gdb. It will either be in a draft or final state depending on if -f was used. 