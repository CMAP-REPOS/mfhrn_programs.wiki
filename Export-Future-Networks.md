This page describes u_export_future_networks.py, a utility to export future networks. 

This utility is a combination of the [Export Future Network](https://github.com/CMAP-REPOS/mhn_programs/wiki/Export-Future-Network-%28Utilities%29-Tool) and [Update MHN Base Year](https://github.com/CMAP-REPOS/mhn_programs/wiki/Update-MHN-Base-Year-%28Utilities%29-Tool) utilities in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. 

The idea behind this utility is that you can generate as many future networks as you want. If you just want 2020, you can just put 2020 in the years csv. If you want 2020 and 2025, then you can put both in the years csv. And so on. 

The way it generates a future network is to update the base year to another year. When that happens, both the highway links and the project table will be affected. Say you update to 2020's highway network. Then of course, if you apply another year of changes to it, then you will have 2021's highway network! The idea behind this is that every year's highway network builds off of the previous year's highway network.

The other idea is to think of project changes arithmetically. For example, say you have a skeleton link in the base year of 2015 which is built by a project in 2020 and then modified by another project in 2021. So right now, in the project table, the change for 2020 is stored as 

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