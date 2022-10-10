# Accessor
Shares name with the glTF data type, but is used in different context.

Accessor is simply a tuple with 2 or 3 strings inside it which are used to find an object or bone. They are expected to be in this order:
1. Name of the object
2. Library file path
3. Bone name

For example `("Cube", None)` will find the object named "Cube" that belongs to the file itself, while `("Cube", "//imported_library.blend")` will find the object named "Cube" that belongs to file "imported_library.blend". Any time user passes in a pure string, such as "Cube", it will automatically be converted to `("Cube", None)` internally. Bones work on the same basis but require a third string which is simply the name of the bone, and the object must be of `Armature` type.