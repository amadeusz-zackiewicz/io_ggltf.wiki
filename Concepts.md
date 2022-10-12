## Blender vs glTF
Blender and glTF uses different terminology for objects that function identically, for example bones become nodes, here is a quick overview:
Blender | glTF
:---: | :---:
Object | Node
Bone | Node
Mesh | Mesh
Armature | Skin
Material | Material

# Accessor
Shares name with the glTF data type, but is used in different context.

Accessor is simply a tuple with 2 or 3 strings inside it which are used to find an object or bone. They are expected to be in this order:
1. Name of the object
2. Library file path
3. Bone name

For example `("Cube", None)` will find the object named "Cube" that belongs to the file itself, while `("Cube", "//imported_library.blend")` will find the object named "Cube" that belongs to file "imported_library.blend". Any time user passes in a pure string, such as "Cube", it will automatically be converted to `("Cube", None)` internally. Bones work on the same basis but require a third string which is simply the name of the bone, and the object must be of `Armature` type.

# Bucket
Bucket is an object containing all the instructions, settings and other information required to gather and export data to glTF file and can essentially be treated as a file itself. This object **should not be modified by the user directly** and it is intended to be passed to methods which will perform all neccessary checks and modify the object for the user.

Think of it as a bucket containing list of things to do.

# Redundancy checks
Redundancy check prevents duplicates of same data being collected. This is set to `True` by default for everything except Nodes.
- Checks can be disabled by either changing the default behaviour in the settings or using checkRedundancy argument in functions. If checkRedundancy is not provided, it means that the current method does not support duplicate checks.
- If you require the same instance of an object, for example you need a mesh to be included in the file twice but with different settings, set this to `False`.