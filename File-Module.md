This module is used to abstract creating a bucket and exporting it to disk.

## create_bucket
Create a new bucket.
Argument| Description
--- | ---
`filePath` | Directory to which the file will be exported to, without the name of the file, to use relative pathing start the path with `//`
`fileName` | Name of the file which will be exported, without the extension (`.gltf` / `.glb`)
`binPath` | Relative path from the main file where the binary files will be exported to, defaults to `/bin`
`fileType` | File type, available options:<br />1.  FILE_TYPE_GLTF <br />2. FILE_TYPE_GLB <br />3. FILE_TYPE_GLTF_EMBEDDED <br /> Defaults to `FILE_TYPE_GLB`

## dump_bucket
Export the bucket to file. This **will delete** the variable.
Parameter | Description
--- | ---
`bucket` | The bucket to be exported
