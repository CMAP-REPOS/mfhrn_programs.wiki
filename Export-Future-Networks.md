This page describes u_export_future_networks.py, a utility to export future highway networks. To use this utility, run 

`[path-to-utility] (version)` in the command line where version is specified as either "draft" or "final." If you specify draft, the output will contain some helper notes and descriptions describing what was modified, and skeleton links are left in. 

This utility is a translation of the [Export Future Network](https://github.com/CMAP-REPOS/mhn_programs/wiki/Export-Future-Network-%28Utilities%29-Tool) utility in the [mhn_programs](https://github.com/CMAP-REPOS/mhn_programs) repository. It does NOT work with bus data. 

The idea behind this utility is that you can generate as many future networks as you want. If you just want 2020, you can just put 2020 in the years csv. If you want 2020 and 2025, then you can put both in the years csv. And so on.  