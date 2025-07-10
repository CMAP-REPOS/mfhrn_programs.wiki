Here, the base links and nodes will be checked. If any errors are found, they will crash the program, so you HAVE to fix them. 

## Nodes

- **Each NODE ID must be unique**- nodes cannot share IDs. 

## Links

- **ANODE-BNODE combos must be unique**- one link cannot have ABB ANODE-BNODE-0 and another link ABB ANODE-BNODE-1. A link must have a unique ANODE-BNODE combo, and it must be in only 1 state (regular or existing). 
- **Links which share two common nodes must have DIRECTIONS == 1**: if link i is ANODE-BNODE and link j is BNODE-ANODE, then both i and j must have DIRECTIONS == 1.