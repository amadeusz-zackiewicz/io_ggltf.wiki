## based_on_object
Get the mesh as seen in viewport
Argument | Type |Description
--- | --- | --- 
`bucket`| `Bucket` |
`objAccessor`| `tuple` or `str` | The accessor of the blender object.
`normals` | `bool` | Should the normals be included. Defaults to `True`
`tangents` | `bool` | Should tangents be calculated Defaults to `False`
`uvMaps` | `list[str]` | Names of the UV maps to include
`vertexColors` | `list[str]` | Names of the vertex colors to include
`skinID` | `int` | ID of the skin to use for bone weights
`shapeKeys` | `list[str]` | Names of shape keys to include
`shapeKeyNormals` | `bool` | Should the shape key normals be included
`checkRedundancy` | `bool` | Prevent duplicates. Defaults to `True`
`autoAttach` | `bool` | Try to automatically attach itself to it's own node. Defaults to `True`
`name` | `str` | Override the name of the mesh.

## merged_based_on_hierarchy