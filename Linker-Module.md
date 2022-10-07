## node_to_node
Make one node become child of the other node.
Argument | Description
--- | ---
`bucket` | The bucket to add instructions to
`childNodeID` | The ID of the node that will be the child
`parentNodeID` | The ID of the node that will be the parent
## mesh_to_node
Add mesh data to this node.
Argument | Description
--- | ---
`bucket` | The bucket to add instructions to
`meshID` | The ID of the mesh that will be appended
`nodeID` | The ID of the node to append to
`forceOverride` | Substitute the mesh in case one was already appended. Defaults to `True`
## skin_to_node
Add skin data to this node.
Argument | Description
--- | ---
`bucket` | The bucket to add instructions to
`skinID` | The ID of the skin that will be appended
`nodeID` | The ID of the node to append to
`forceOverride` | Substitute the mesh in case one was already appended. Defaults to `True`