This page describes u_export_future_networks.py, a utility to export future networks. To use this utility, run 

`[path-to-utility] (version)` in the command line where version is specified as either "draft" or "final." If you specify draft, the output will contain some helper notes and descriptions describing what was modified, and skeleton links are left in. 

This utility is a combination of the [Export Future Network](https://github.com/CMAP-REPOS/mhn_programs/wiki/Export-Future-Network-%28Utilities%29-Tool) and [Update MHN Base Year](https://github.com/CMAP-REPOS/mhn_programs/wiki/Update-MHN-Base-Year-%28Utilities%29-Tool) utilities in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. 

The idea behind this utility is that you can generate as many future networks as you want. If you just want 2020, you can just put 2020 in the years csv. If you want 2020 and 2025, then you can put both in the years csv. And so on. 

The way it generates a future network is to update the base year to another year. When that happens, both the highway links and the project table will be affected. Say you update to 2020's highway network. Then of course, if you apply another year of changes to it, then you will have 2021's highway network! The first idea behind this utility is that every year's highway network builds off of the previous year's highway network.

The second idea is to think of project changes arithmetically. This idea is talked about more in [[go_forward_one_year(current_year)]]. If you really want to know how this works (like if you want to check the logic for QC), make sure you understand that method. 