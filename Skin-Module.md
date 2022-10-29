## based_on_object
Create a skin based on armature object.
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
objAccessor | `tuple` or `str` | Accessor of the object.
getInverseBinds | `bool` | Include matrices used to calculate vertex positions for the mesh. Defaults to `True`.
forceRestPose | `bool` | Force the armature into the rest pose before bone calculating transformations. Defaults to `True`.
boneBlackList | `set` | Any bones and their children with names contained in the set will be excluded.
boneFilters | `list[tuple[str, bool]]` | List of filters used to exlude bones and their children based on regular expression.
attachmentBlacklist | `set` | Attachments consist of objects parented to the bones. Any objects and their children with names contained in the set will be excluded.
attachmentFilters | `list[tuple[str, bool]]` | Attachments consist of objects parented to the bones. List of filters used to exlude objects and their children based on regular expression.
rigifyFlags | `int` | Will only work on rigify armature. Flags used to automate stripping bones from rigify armatures. This drastically changes how the filtering works and might produce unpredictible results if used with other filters. Recommended flags from Constants: `RIGIFY_ONLY_DEFORMS` and ` RIGIFY_ONLY_ORIGINAL`. Defaults to `RIGIFT_ONLY_DEFORMS`.
autoAttach | `bool` | Try to automatically attach itself to it's own node. Defaults to `True`

Returns: `int` ID of the skin.

## based_on_object_modifiers
This will merge multiple armatures into one, requires bones across all armatures to have unique names to work correctly.
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
objAccessor | `tuple` or `str` | Accessor of the object containing the modifiers.
getInverseBinds | `bool` | Include matrices used to calculate vertex positions for the mesh. Defaults to `True`.
forceRestPose | `bool` | Force the armature into the rest pose before bone calculating transformations. Defaults to `True`.
boneBlackList | `set` | Any bones and their children with names contained in the set will be excluded.
boneFilters | `list[tuple[str, bool]]` | List of filters used to exlude bones and their children based on regular expression.
attachmentBlacklist | `set` | Attachments consist of objects parented to the bones. Any objects and their children with names contained in the set will be excluded.
attachmentFilters | `list[tuple[str, bool]]` | Attachments consist of objects parented to the bones. List of filters used to exlude objects and their children based on regular expression.
rigifyFlags | `int` | Will only work on rigify armature. Flags used to automate stripping bones from rigify armatures. This drastically changes how the filtering works and might produce unpredictible results if used with other filters. Recommended flags from Constants: `RIGIFY_ONLY_DEFORMS` and ` RIGIFY_ONLY_ORIGINAL`. Defaults to `RIGIFT_ONLY_DEFORMS`.
autoAttach | `bool` | Try to automatically attach itself to it's own node. Defaults to `True`

Returns: `int` ID of the combined skin.