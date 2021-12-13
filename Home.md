# Node Groups

Node groups may be used to reduce the repetitive usage of logic nodes in a node tree and make the tree more elegant.

## Usage

Armory `logic node trees` can be used as `node groups` in other `logic node trees`. To create a new `node group`, first create a new `logic tree`. In this tree, add a `Group Input Node` and/or a `Group Output Node`. So a `node group` may have just an input, just an output or both an input and an output. 

Note that each `logic node tree` can have only one `Group Input Node` and one `Group Output Node`.

Once the group inputs and/ or outputs are added, they may be connected with more logic nodes for functionality. To use this `node group` in other `logic node trees`, add a `Call Node Group` node in the other tree and select the node tree to be used as a group.

## Examples
### Example 1
Group with both inputs and outputs:
![Example 1](https://github.com/QuantumCoderQC/armory_wiki_images/blob/master/logic_nodes/_introduction/node_group_example_1.PNG)
### Example 2
Group with outputs only:
![Example 2](https://github.com/QuantumCoderQC/armory_wiki_images/blob/master/logic_nodes/_introduction/node_group_example_2.PNG)
### Example 3
Group inputs only:
![Example 3](https://github.com/QuantumCoderQC/armory_wiki_images/blob/master/logic_nodes/_introduction/node_group_example_3.PNG)

## Special Cases
- Function nodes will not work when used inside a `node group`. However, it will work if used outside of the `node groups` itself.
- Variable nodes are fully supported in a `node group`.
- Live patching does not work for nodes inside a `node group`. Any node outside a `node group` supports live patching.
