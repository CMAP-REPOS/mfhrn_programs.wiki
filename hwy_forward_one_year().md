hwy_forward_one_year()

** Basic Concept ** 

The way it generates a future network is to update the base year to another year. When that happens, both the highway links and the project table will be affected. Say you want to update to 2020's highway network. Then of course, if you apply another year of changes to it, then you will have 2021's highway network! The first idea behind this method is that every year's highway network builds off of the previous year's highway network.

The second idea is to think of project changes arithmetically.

** Project Arithmetic ** 


Say you have a skeleton link in the base year of 2015 which is built by a project in 2020 and then modified by another project in 2021. So right now, in the project table, the change for 2020 is stored as 

$$base + action = base + 4$$

The change for 2021 is also stored as 

$$base + action = base + 4$$

The reason both changes are stored like that is because you can't apply a modification to a skeleton link, but more importantly to ensure that projects are independent of each other. Then if the project in 2020 is discontinued, the project in 2021 is still valid. 

However, when you update the base year to 2020, then 2021's project coding is now invalid, because now this link is no longer a skeleton link, and you can't apply 4 to a regular link! So you can actually think of 2020's change as 

$$base + action1 = base + 4$$ 

and 2021's change as 

$$base + action1 + action2 = base + 4 + 1$$ 

In 2020's highway link coding, it's now $base + action1$. So in the project table, we can do 

$$base + action1 + action2 - (base + action1) = action2 = 1$$

Thus, now action code 4 being applied to a skeleton link, becomes action code 1 being applied to a regular link. 


**4. If a skeleton link has action code 2 applied to it, then it should not already exist.**  

That means the skeleton link cannot have been added (code 4) in a previous year.

**5. If a regular link changes to a skeleton link, then it cannot change back to a regular link.** 


**3. action 2 --> should really be action 4**

the weird situation where... 1 + 2 + 3