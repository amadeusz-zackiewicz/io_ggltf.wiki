## Blender vs glTF
Blender and glTF uses different terminology for objects that function identically, here is a quick overview:
Blender | glTF
:---: | :---:
Animation | Animation
Object | Node
Bone | Node
Mesh | Mesh
Armature | Skin
Material | Material

# Bucket
Bucket is an object containing all the instructions, settings and other information required to gather and export data to glTF file and can essentially be treated as a file itself. This object **should not be modified by the user directly** and it is intended to be passed to methods which will perform all neccessary checks and add information to the Bucket.

Think of it as a bucket containing list of things to do.

# Accessor
Shares name with the glTF data type, but is used in different context.

Accessor is simply a tuple with 2 or 3 strings inside it which are used to find an object or bone. They are expected to be in this order:
1. Name of the object
2. Library file path
3. Bone name

For example `("Cube", None)` will find the object named "Cube" that belongs to the currently open file, while `("Cube", "//imported_library.blend")` will find the object named "Cube" that belongs to file "imported_library.blend". Any time user passes in a literal string, such as "Cube", it will automatically be converted to `("Cube", None)` internally. Bones work on the same basis but require a third string which is simply the name of the bone, and the object must be of `Armature` type.

# `None` is default
Most function parameters are set to `None`, indicating that a value should be pulled from settings or functionality should be ommited. If you wish to override the default behaviour either set value for the parameter or override the default settings using the [Settings](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Settings-Module) module.

# Redundancy checks
Redundancy check prevents duplicates of same data being collected. This is set to `True` by default for everything except Nodes.
- Checks can be disabled by either changing the default behaviour in the settings or using checkRedundancy argument in methods. If checkRedundancy is not provided, it means that the current method does not support duplicate checks.
- If you require the same instance of an object, for example you need a mesh to be included in the file twice but with different data, set this to `False`.

# Rigify flags
Rigify flags act as a hint on which bones to exclude from the armatures. It is highly recommended that you only use `RIGIFY_ONLY_DEFORMS` or `RIGIFY_ONLY_ORIGINAL`.

Flag | Real flags
--- | ---
`RIGIFY_ONLY_DEFORMS` | `RIGIFY_INCLUDE_DEFORMS` \| `RIGIFY_INCLUDE_ROOT` \| `RIGIFY_TRIM_NAMES`
`RIGIFY_ONLY_ORIGINAL` | `RIGIFY_INCLUDE_ORIGINAL` \| `RIGIFY_INCLUDE_ROOT` \| `RIGIFY_TRIM_NAMES`

Flag | Description
--- | ---
`RIGIFY_INCLUDE_CONTROLS` | Include all bones that do not start with `DEF-` or `ORG-`
`RIGIFY_INCLUDE_DEFORMS` | Include bones that start with `DEF-`
`RIGIFY_INCLUDE_ORIGINAL` | Include bones that start with `ORG-`
`RIGIFY_INCLUDE_ROOT` | Include the root bone
`RIGIFY_TRIM_NAMES` | Automatically trim names, only works when using either **one** of `RIGIFY_INCLUDE_DEFORMS` or `RIGIFY_INCLUDE_ORIGINAL`
