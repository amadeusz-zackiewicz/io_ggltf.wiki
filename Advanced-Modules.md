# Concepts
This page explains certains concepts that are used by the advanced set of modules. The advanced set comes with a module for each type of object that a glTF file can contain (WIP), with exception of the low level objects such as buffers and accessors.

## Bucket
Bucket is an object containing all the **instructions** and **settings** required to produce a glTF file and can essentially be treated as a file. This object **should not be modified by the user directly** and it intended to be passed to methods which will perform all neccessary checks and write the instructions as per user's specification.

## Redundancy checks
Redundancy check prevents duplicates of same data being collected. This is set to `True` by default for everything except Nodes. 
- If you require the same instance of an object, for example a mesh to be included in the file twice but with different settings, set this to `False`

## Blender vs glTF
Blender and glTF uses different terminology for the some of the types of objects for example bones become nodes, here is a quick overview:
- Object = Node
- Bone = Node
- Mesh = Mesh
- Armature = Skin