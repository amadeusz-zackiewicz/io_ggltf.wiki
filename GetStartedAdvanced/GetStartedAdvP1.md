# Getting started: Advanced Part 1 - Exporting basic model


<div align="right">
    <a href=https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvP2><b>Part 2 - Advanced mesh handling</b></a>
</div>

In this part you will export the default cube into a file and learn about attaching different data types to each other.

It is recommended that you read [this](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Concepts) page first so that you are familiar with some of the concepts.

## Basic export

First let us import the required module and write the minimum required code to get something exported. You can either copy the code from below or use the `Quick start` button from the side panel.

<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/quick_start.png">
</div>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)
File.dump_bucket(bucket)
```

Feel free to override the `filePath` to suit your needs, currently it will export to the same location the blend file is in, so if haven't saved it yet, I recommend you do so now. If you are on windows you will have to use raw strings due to windows paths containing illegal characters, to do simply add `r` in front the string, like this:

```python
filePath=r"C:\MyPath\To\Somewhere"
```

Alternatively use double `\` like this:

```python
filePath="C:\\MyPath\\To\\Somewhere"
```

Run the script by pressing the following button:
<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/run_script.png">
</div>

This will produce a file without anything inside. That is because we need actually add the things we want. For now let us break it down a bit.
1. We imported both the `Advanced` module and `Constants` into our script. This gives access to the functions we need.
2. Using the `File` module we created a `bucket` which holds all the required information on how to assemble the file.
3. Using the `File` module again we dumped the bucket, saving it into the disk. 

More Info: [File module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/File-Module)

`FILE_TYPE_GLB` comes from the `io_ggltf.Constants`, for details please take a look [here](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/File-Module).

## Adding the cube
To add the cube we simply need to use the `Node` module. We have 2 options, we can either type it in manually or use the advanced snippet library from the side panel.

<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/node_based_on_object.png">
</div>

Using the advanced snippet library will paste the following line into your text file:
```python
Node.based_on_object(bucket, objAccessor, parent=None, checkRedundancies=None, name=None, autoAttachData=None, inSpace=None, sceneID=None)
```

Whoah, that is a lot of parameters. Lucky for us, for this example we only need two. So we can remove everything except the following:

```python
Node.based_on_object(bucket, "Cube")
```

If you ever need help with particular function you can always click on the help button, which will open a web page containing the documentation for it.

<div align="center">
    <img src="https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvanced/images/node_based_on_object_docs.png">
</div>

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

Node.based_on_object(bucket, "Cube")

File.dump_bucket(bucket)
```

</details>

More info: [Node Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Node-Module)

You can now run the script again.

But wait, when I open the file, it still looks empty? Yes that is because you added the Node, but not the Mesh. By default the `Node` module does not add data, you can override this behaviour in two ways:
1. Using `Settings` module and changing the `BUCKET_SETTING_NODE_AUTO_ATTACH_DATA` to `True`.
2. Changing the `autoAttachData` parameter to `True`.

More info: [Settings Module](https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/Settings-Module)

For this example we will simply override the parameter:

```python
Node.based_on_object(bucket, "Cube", autoAttachData=True)
```

<details>
<summary>Full code</summary>

```python
from io_ggltf.Advanced import *
from io_ggltf.Constants import *

bucket = File.create_bucket(filePath="//", fileName="cube_export", binPath="bin/", fileType=FILE_TYPE_GLB)

Node.based_on_object(bucket, "Cube", autoAttachData=True)

File.dump_bucket(bucket)
```

</details>

If you run the script again the file will now contain the cube. While in most situations this will suffice, using the automatic attachment gives up a lot of control over how the mesh is exported. In the next part you will get more familiar with using the `Mesh` and `Attach` modules.

<div align="right">
    <a href=https://github.com/amadeusz-zackiewicz/io_ggltf/wiki/GetStartedAdvP2><b>Part 2 - Advanced mesh handling</b></a>
</div>
