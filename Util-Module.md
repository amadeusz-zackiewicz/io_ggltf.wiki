## pattern_replace_node_names
Replace all node names based on the pattern.
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
pattern | `str` | Regular expression pattern.
replacement | `str` | Replacement string.

## pattern_replace_mesh_names
Replace all mesh names based on the pattern.
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
pattern | `str` | Regular expression pattern.
replacement | `str` | Replacement string.

## pattern_replace_all_names
Replace all mesh and node names based on the pattern.
Argument | Type |Description
--- | --- | --- 
bucket | `Bucket` |
pattern | `str` | Regular expression pattern.
replacement | `str` | Replacement string.

## create_filter
Create a filter.
Argument | Type |Description
--- | --- | --- 
pattern | `str` | Regular expression pattern.
whitelist | `bool` | `True` = Whitelist, exclude if the pattern fails to find a match, `False` = Blacklist, exclude if pattern finds a match.