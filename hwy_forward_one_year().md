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

When we apply the changes, no geometric changes are being made to the highway network. Only the attributes of the links change. The most important attribute of the link is whether it's a skeleton or regular link, and the change to that is applied to the column NEW_BASELINK. I will refer again to this graphic from the information section on the [[MHN]].

![A graphic describing the project action codes](https://github.com/CMAP-REPOS/mfhrn_programs/blob/main/images/action_codes.jpg)

- **Action 1** - BASELINK = 1 -> NEW_BASELINK = 1
- **Action 2** - BASELINK = 0 -> NEW_BASELINK = 1
- **Action 3** - BASELINK = 1 -> NEW_BASELINK = 0
- **Action 4** - BASELINK = 0 -> NEW_BASELINK = 1

### Action 1

Action 1 modifies the links. This is pretty straightforward. 

In the project table, if there is an action 1 being applied to a link in 2016, and then an action 1 being applied to the same link in 2017, then when we push the base year up to 2016, the 2017 row will have a note saying that the link has been modified already. Also, for example, if action 1 changes the number of lanes to 3 in 2016, and it also changes the number of lanes to 3 in 2017, then 2017's lane change becomes 0 (as there are now already 3 lanes). 

### Action 2 

Action 2 populates the attributes with the replaced link attributes, and switches NEW_BASELINK from 0 to 1. 

In the project table, if there is an action 2 being applied to a link in 2016, and then an action 2 being applied to the same link in 2017, then when we push the base year up to 2016, the latter row will have USE set to 0 (as when a link is replaced, it cannot be replaced again). 

If there is an action 2 being applied to a link in 2016, and then an action 4 being applied to the same link as 2017, then when we push the base year up to 2016, the latter row will change from a 4 -> 1. If we replaced a link, we can't add it again; we can only modify it. 

### Action 3 

Action 3 deletes a link by switching NEW_BASELINK from 1 to 0. 

In the project table, all further project-actions on that link will have USE set to 0. If a link is deleted, it can't be modified again, and if it's deleted, it can't be deleted again.

A special case is that if Link A is deleted in 2016, and Link B replaces Link A in 2017, then when we push the base year up to 2016, replace becomes add (2->4). The code populates the action code 4 row with Link A's attributes before Link A is deleted. 

### Action 4 

Action 4 adds a link by switching NEW_BASELINK from 0 to 1. 

In the project table, if there is action 4 being applied to a link in 2016, and an action 2 being applied to a link in 2017, then when we push the base year up to 2016, the latter row will have USE set to 0. 

Further rows with action 4 on it will have their action code changed from 4 to 1 (as if we add a link we can't add it again, we can only modify it) and the attributes on the row will be changed accordingly. 