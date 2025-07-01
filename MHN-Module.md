The MHN module refers to MHN.py. This file contains the MasterHighwayNetwork class, which describes the attributes and methods of the MasterHighwayNetwork object. 

### Attributes

Some of the attributes include the following:

- **in_GDB**: a path to MHN.gdb 
- **hwyproj_df**: a dataframe containing a table of the highway projects merged with their completion years. 

So like if you make an MasterHighwayNetwork object called MHN, `MHN.in_GDB` will give you the path to the MHN gdb and `MHN.hwyproj_df` will give you the project dataframe. These attributes are really just for ease of access and I won't list all of them. 

### Methods

- generate_base_year(): makes a copy of the GDB in the output directory with the relationships removed. 
- [[clean_base_project_table()]]: gets the base project table in a good shape. See the page for more information. 
- [[go_forward_one_year()]]: moves the base year up one year. See the page for more information. 


Now that we understand the rules and restrictions, let's consider special situations. 

<details> 
<summary>The project table will be checked for these things in the code.</summary>
<br>
<ul>
<li>Any link should only be replaced once. // nevermind</li>
<li>Any link should only be deleted once. // nevermind </li>
<li>If a skeleton link is replacing a regular link, then that regular link MUST be deleted along with it.</li>
<li>If a skeleton link has action code 2 applied to it, then it MUST have a regular link that it gets its attributes from. That means the regular link it replaces cannot have been deleted (code 3) in a previous year. // nevermind </li>
<li>If a skeleton link has action code 2 applied to it, then it should not already exist. That means the skeleton link cannot have been added (code 4) in a previous year. </li>
</ul>
</details>

Changes which only apply to a certain time of day (TOD) will be considered separately. 

Also, since action code 1 cannot be applied to skeleton links, skeleton links are updated with action code 4. For example, if you are adding a new lane in year 2027, and then changing the mode in 2030, you'd have to code both of these actions as 4. However, once the new lane is added in 2027, it's no longer a skeleton link, which means that changing the mode in 2030 should be coded as 1 instead.