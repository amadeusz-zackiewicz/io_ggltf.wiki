# List of setting names:
### Node related
* BUCKET_SETTING_REDUNDANCY_CHECK_NODE
* BUCKET_SETTING_NODE_DEFAULT_PARENT_SPACE
* BUCKET_SETTING_NODE_AUTO_ATTACH_DATA
### Mesh related
* BUCKET_SETTING_INCLUDE_MESH
* BUCKET_SETTING_REDUNDANCY_CHECK_MESH
* BUCKET_SETTING_MESH_GET_NORMALS
* BUCKET_SETTING_MESH_GET_TANGENTS
* BUCKET_SETTING_MESH_GET_UVS
* BUCKET_SETTING_MESH_GET_VERTEX_COLORS
* BUCKET_SETTING_MESH_GET_SHAPE_KEYS
* BUCKET_SETTING_MESH_GET_SHAPE_KEYS_NORMALS
* BUCKET_SETTING_MESH_MAX_BONES
* BUCKET_SETTING_MESH_AUTO_ATTACH
### Skin related
* BUCKET_SETTING_REDUNDANCY_CHECK_SKIN
* BUCKET_SETTING_INCLUDE_SKIN
* BUCKET_SETTING_SKIN_GET_INVERSED_BINDS
* BUCKET_SETTING_SKIN_FORCE_REST_POSE
* BUCKET_SETTING_SKIN_RIGIFY_FLAGS
* BUCKET_SETTING_SKIN_AUTO_ATTACH

## set_setting
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
setting | `str` | Name of the setting
value | `any` | Value of the setting

## get_setting
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
setting | `str` | Name of the setting

Returns: `any` value of the setting.
## get_default
Argument | Type |Description
--- | --- | --- 
setting | `str` | Name of the setting

Eeturns `any` value of the setting.