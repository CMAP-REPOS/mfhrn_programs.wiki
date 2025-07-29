Here, the base links and nodes will be checked, along with the project feature class. Errors will be written to a text file in the output folder called "base_feature_class_errors." If there are any errors at all, they will crash the program, so you HAVE to fix them. 

It is important to check for uniqueness and good relationships in relational data. See [[Highway Data]] for a diagram of this idea. 

## Nodes

- **Each NODE ID must be unique**- nodes cannot share IDs. 
- **Nodes must not be disconnected** - if a node does not appear as the ANODE or BNODE of any link, then it is disconnected. 

## Links

- **ANODE and BNODE must be present in the node feature class** - A link must have valid end nodes. 
- **ANODE-BNODE combos must be unique**- one link cannot have ABB ANODE-BNODE-0 and another link ABB ANODE-BNODE-1. A link must have a unique ANODE-BNODE combo, and it must be in only 1 state (regular or existing). 
- **Links which share two common nodes must have DIRECTIONS == 1**: if link i is ANODE-BNODE and link j is BNODE-ANODE, then both i and j must have DIRECTIONS == 1.

## Projects

- **Each TIPID must be unique** - a TIPID must uniquely define a project.

TODO: check for multipart links

TODO: check for valid values for each row. 