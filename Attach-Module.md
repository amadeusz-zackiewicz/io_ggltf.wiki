This module can be used to attach data to nodes or add children manually.

## node_to_node
Make one node become child of the other node.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
childNodeID | `int` | The ID of the node that will become the child.
parentNodeID | `int` | The ID of the node that will become the parent.

## mesh_to_node
Add mesh data to a node.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
meshID | `int` | The ID of the mesh that will be attached.
nodeID | `int` | The ID of the node to attach to.
forceOverride | `bool` | Overwrite the current mesh in case one is already present. Defaults to `True`.

## skin_to_node
Add skin data to a node.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
skinID | `int` | The ID of the skin that will be attached.
nodeID | `int` | The ID of the node to attach to
forceOverride | `bool` | Overwrite the current skin in case one is already present. Defaults to `True`

# Unsafe
Any method marked unsafe uses accessors to find the ID automatically, this simply takes the last recorded ID that was return for that accessor. They are useful if you do not know the ID. If they fail, they will throw an exception.

## node_to_node_unsafe
Make one node become child of the other node without knowing their IDs.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
childNodeAccessor | `tuple` or `str` | The accessor of the child node.
parentNodeAccessor | `tuple` or `str` | The accessor of the parent node.

## mesh_to_node_unsafe
Attach a mesh to node without knowing their IDs.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
meshAccessor | `tuple` or `str` | The accessor of the mesh.
nodeAccessor | `tuple` or `str` | The accessor of the node.

## skin_to_node_unsafe
Attach a skin to node without knowing their IDs.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
skinAccessor | `tuple` or `str` | The accessor of the skin.
nodeAccessor | `tuple` or `str` | The accessor of the node.

## skin_to_unsafe_node
If you know the ID of the skin but not the node.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
skinID | `int` | The ID of the skin.
nodeAccessor | `tuple` or `str` | The accessor of the node.

## mesh_to_unsafe_node
If you know the ID of the mesh but not the node.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
skinID | `int` | The ID of the mesh.
nodeAccessor | `tuple` or `str` | The accessor of the node.