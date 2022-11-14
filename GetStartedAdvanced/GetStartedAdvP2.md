# Getting started: Advanced Part 2 - Advanced mesh handling

<div align="right">
    <a href=https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvP3><b>Part 3 - Make it a button</b></a>
</div>

<details>
<summary>Full code from previous part</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

Node.based_on_object(bucket, "Cube", autoAttachData=True)

File.dump_bucket(bucket)
```

</details>

In previous part we managed to get the basic cube exported, and in this part you will learn how take advantage of the `Mesh` and `Attach` module.

First let us separate the mesh and node. First remove the `autoAttachData` parameter or set it to `False`, and add variable to store our nodeID.

```python
cubeNode = Node.based_on_object(bucket, "Cube")
```

Then use the function library to paste in `Mesh.based_on_object` function:

```python
Mesh.based_on_object(bucket, objAccessor, normals=None, tangents=None, uvMaps=None, vertexColors=None, boneInfluenceCount=None, skinID=None, shapeKeys=None, shapeKeyNormals=None, shapeKeyTangents=None, shapeKeyUVs=None, checkRedundancy=None, autoAttach=None, name=None, origin=None)
```

As before we can remove most of the parameters, but this we will explicitly state that we want the default `UVMap` included:

```python
Mesh.based_on_object(bucket, "Cube", uvMaps="UVMap")
```

More info: [Mesh Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Mesh-Module)

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

cubeNode = Node.based_on_object(bucket, "Cube")
Mesh.based_on_object(bucket, "Cube", uvMaps="UVMap")

File.dump_bucket(bucket)
```

</details>

Running this code we will get the exact same result as last time, one thing to note here is that just like the node functions contain a parameter to automatically include their own data, the mesh functions also have an option to automatically attach themselves to the **last node added based on their object**, it is important to add the node first if you want to use this functionality, otherwise you will get an exception or it might attach itself to an incorrect node.

Splitting your code like this allows for far more control on what the mesh will contain, for example you can specify any number of UV maps, vertex colors or shape keys, which is not possible to do when using automated functionality. On top of that we can specify custom origins and even merge multiple meshes into one.

So let us try that now.

## Merging meshes

Add torus or any other generic mesh of your choice and parent it to the cube. I will be using a `Torus` for this example. Make sure the new mesh contains a UV map called `UVMap`:

<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/torus_example.png">
</div>

I will also add an empty and place it somewhere in the torus:

<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/add_empty.png">
</div>

Now you can add the empty as a new node, then remove the old `Mesh.based_on_object` and replace it with `Mesh.merged_based_on_hierarchy`. Once again remove all of the parameters except what we need. This time I will also specify a name for my new mesh.

```python
emptyNode = Node.based_on_object(bucket, "Empty")
mergedMesh = Mesh.merged_based_on_hierarchy(bucket, "Cube", uvMaps="UVMap", name="MyMergedMesh")
```
<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

cubeNode = Node.based_on_object(bucket, "Cube")
emptyNode = Node.based_on_object(bucket, "Empty")
mergedMesh = Mesh.merged_based_on_hierarchy(bucket, "Cube", uvMaps="UVMap", name="MyMergedMesh")

File.dump_bucket(bucket)
```

</details>

If you run the code now, we will not end up with a file containing the `Cube` and `Empty` and a `MyMergedMesh` mesh attached to `Cube`:

<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/merged_mesh_import.png">
</div>

## Custom origin

Now what if you wanted to use the `Empty` as the orign point of your mesh? To achieve that you simply need to add `origin` parameter to the mesh function and provide with an object accessor, like so:

```python
mergedMesh = Mesh.merged_based_on_hierarchy(bucket, "Cube", uvMaps="UVMap", name="MyMergedMesh", origin="Empty")
```

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

cubeNode = Node.based_on_object(bucket, "Cube")
emptyNode = Node.based_on_object(bucket, "Empty")
mergedMesh = Mesh.merged_based_on_hierarchy(bucket, "Cube", uvMaps="UVMap", name="MyMergedMesh", origin="Empty")

File.dump_bucket(bucket)
```

</details>

If you run the code now you might notice something strange. While the mesh was merged correctly and is now using `Empty` as its origin point, it has also attached itself to the `Empty` instead of `Cube`. That is because the automatic attachment will prioritise the object given as origin over it's original.

Next you will learn how to change that.

## Attaching

More info: [Attach Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Attach-Module)

So far we have been using automatic attachment to ease our workflow a little bit, however sometimes the automatic attachment does not do exactly what we need, so let us specify that we don't want to use automated attachment:

```python
mergedMesh = Mesh.merged_based_on_hierarchy(bucket, "Cube", uvMaps="UVMap", name="MyMergedMesh", origin="Empty", autoAttach=False)
```

Since we now disabled the attachment we need to do it manually in order to get our mesh back onto the node, to do that we will be using `Attach.mesh_to_node` function. You might've realised that I have made sure to assign a variable each time a function was used, that was to ensure that I get the ID of the nodes or meshes that I'm adding; while it was useless before, most `Attach` functions require you to know IDs in order to make use of them.

```python
Attach.mesh_to_node(bucket, mergedMesh, cubeNode)
```

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

cubeNode = Node.based_on_object(bucket, "Cube")
emptyNode = Node.based_on_object(bucket, "Empty")
mergedMesh = Mesh.merged_based_on_hierarchy(bucket, "Cube", uvMaps="UVMap", name="MyMergedMesh", origin="Empty", autoAttach=False)

Attach.mesh_to_node(bucket, mergedMesh, cubeNode)

File.dump_bucket(bucket)
```

</details>

Now if you run the code again you will notice that the mesh is once again attached to `Cube`. Meshes can be attached to any number of nodes, as bonus exercise try adding a new empty and then randomly move, rotate and scale it and attach the mesh to it while keeping the old attachment.

Next part you will learn how to make buttons in order to run the script from outside of the text editor.

<div align="right">
    <a href=https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvP3><b>Part 3 - Make it a button</b></a>
</div>