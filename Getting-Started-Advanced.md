# Work In Progress

This a temporary tutorial on how to get a basic model exported.

## Setup

To get started:
1. Open brand new file with a default cube (add one if you have custom start up file)
1. Enable the addon inside the preferences
1. Create a new script in the text editor or in your IDE of choice and then import it.
2. Import the modules into your script:

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *
```

The second line is optional but will make things easier

Before the next step I highly recommend you familiarise yourself with the [concepts](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Concepts).


## Bucket file

Create a bucket first:
```python
bucket = File.create_bucket(filePath="//", filename="MyCube", filetype=FILE_TYPE_GLB)
```
the `FILE_TYPE_GLB` comes from the `io_ggltf.Constants`, for details please take a look [here](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/File-Module).

Now let's add the default cube:

## Adding nodes

```python
Node.based_on_object(bucket, "Cube")
```

More info: [Node Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Node-Module)

## Exporting file

And finally export the file:

```python
File.dump_bucket(bucket)
```

And run the script. This will create a `MyCube.glb` file containing the cube inside it.

However it will not export UV maps, vertex colors or shape keys; to add those in we need to add the mesh manually.

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", filename="MyCube", filetype=FILE_TYPE_GLB)

Node.based_on_object(bucket, "Cube")

File.dump_bucket(bucket)
```

</details>

# Manual mesh

Lets modify the instructions:

```python
Node.based_on_object(bucket, "Cube", autoAttachData=False)
Mesh.based_on_object(bucket, "Cube", uvMaps="UVMap")
```

More info: [Node Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Node-Module), [Mesh Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Mesh-Module)

Setting `autoAttachData` to `False` has prevented the module from automatically adding and attaching the mesh to the node, which allows us to add it manually. 

Using the [Mesh](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Mesh-Module) module we are able to specify what we want the mesh to contain, in this case we want to add a UV map with name `UVMap` which is always present on the default cube.

There is one more thing to note here, our cube mesh needs to be attached to the node in order to be displayed when the file is open, but where is instruction telling it to do that? Just as the node method contains `autoAttachData`, the mesh method also contains `autoAttach` which will automatically attach itself to the last node added based on `Cube`.

Now if you export the file again, you will notice that our cube here again, but this time it contains the UV map.

But what if I wanted to attach my cube mesh to multiple objects?

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", filename="MyCube", filetype=FILE_TYPE_GLB)

Node.based_on_object(bucket, "Cube", autoAttachData=False)
Mesh.based_on_object(bucket, "Cube", uvMaps="UVMap")

File.dump_bucket(bucket)
```

</details>

# Using same mesh for multiple nodes

First lets create an empty object in the scene, named `Empty`, then move it away from center, rotate and scale it randomly.

Then let us modify our instructions once again, this time we will use the [Settings](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Settings-Module) module to override default behaviour.

```python
Settings.set_setting(bucket, BUCKET_SETTING_NODE_AUTO_ATTACH_DATA, False)
Settings.set_setting(bucket, BUCKET_SETTING_MESH_AUTO_ATTACH, False)

cubeNode = Node.based_on_object(bucket, "Cube")
emptyNode = Node.based_on_object(bucket, "Empty")

cubeMesh = Mesh.based_on_object(bucket, "Cube", uvMaps="UVMap")

Attach.mesh_to_node(bucket, cubeMesh, cubeNode)
Attach.mesh_to_node(bucket, cubeMesh, emptyNode)
```

More info: [Settings Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Settings-Module), [Attach Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Attach-Module) 

This is where things start to get a bit more complicated.

First you may notice that we no longer specify `autoAttachData=False` on the cube node, that is because we have used the [Settings Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Settings-Module) to change default behaviour. The same was done for the `autoAttach` on the mesh.

Second is that we now assign a variable to hold IDs of the things we added and then use [Attach Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Attach-Module) to attach them manually.

If you run the script to export the file again, you will not notice that there are two cubes, one on the expected location and one where the empty was placed, inherting its rotation and scale.

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", filename="MyCube", filetype=FILE_TYPE_GLB)

Settings.set_setting(bucket, BUCKET_SETTING_NODE_AUTO_ATTACH_DATA, False)
Settings.set_setting(bucket, BUCKET_SETTING_MESH_AUTO_ATTACH, False)

cubeNode = Node.based_on_object(bucket, "Cube")
emptyNode = Node.based_on_object(bucket, "Empty")

cubeMesh = Mesh.based_on_object(bucket, "Cube", uvMaps="UVMap")

Attach.mesh_to_node(bucket, cubeMesh, cubeNode)
Attach.mesh_to_node(bucket, cubeMesh, emptyNode)

File.dump_bucket(bucket)
```

</details>