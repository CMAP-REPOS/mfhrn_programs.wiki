This method pushes the highway base year up one year, and it isn't an exaggeration to say that the entire HN module hinges on the execution of this method. 

## Basic Concept

There are two ideas that make this method work:

1. This year's highway network builds off the previous year's highway network. 
2. While projects are stored independently of each other in the base year, they affect each other when the base year moves forward. 

The second idea is discussed more in the following section. 

## Project Arithmetic

Say you have a skeleton link in the base year of 2015 which is built by a project in 2020 and then modified by another project in 2021. So right now, in the project table, the change for 2020 is stored as 

$$base + action = base + 4$$

The change for 2021 is also stored as 

$$base + action = base + 4$$

The reason both changes are stored like that is because you can't apply a modification to a skeleton link, but more importantly to ensure that projects are independent of each other. Then if the project in 2020 is discontinued, the project in 2021 is still valid. 

However, when you update the base year to 2020, then 2021's project coding is now invalid, because now this link is no longer a skeleton link, and you can't apply 4 to a regular link! So you can actually think of 2020's change as 

$$base + action1 = base + 4$$ 

and 2021's change as 

$$base + action1 + action2 = base + 4 + 1$$ 

In 2020's highway link coding, the link is now $base + action1$. So in the project table, we can do 

$$base + action1 + action2 - (base + action1)$$
$$=base + action2$$
$$=base + 1$$

Thus, now action code 4 being applied to a skeleton link, becomes action code 1 being applied to a regular link. 

## Method Execution 

Now that the theory of the method has been finalized, all we need to do is execute it. 

First, get_hwy_dfs() is called. We subset the project dataframe to the projects which are being applied to the current year (so for example, if we are pushing the base year up to 2016, we only want 2016's projects) and to the projects with USE = 1. 

Next, we divide the projects by action code. All action 1 rows are applied first, then action 2, then action 3, then action 4. This is to accommodate the instance where Link A is modified (1), then Link B replaces Link A (2), then Link A is deleted (3). This way makes sure that 1->2->3 happens sequentially. 

However, if there are 2 projects which both apply the same action to the same link in the same year, order is NOT guaranteed. 

### Action 1