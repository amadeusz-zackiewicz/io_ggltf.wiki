## add
Add an animation based on the describer.
Argument | Type | Description
--- | --- | ---
bucket| `Bucket` | Bucket to apply this instruction to.
animDescriber | `AnimationDescriber` | The describer used to describe how the animation should be baked.

## create_describer
Function used to create AnimationDescriber object, for more details about this object please check bottom of the page.
Argument | Type | Description
--- | --- | ---
name| `str` | Name of the animation.
frameStart | `float or str` | The frame or timeline marker from which the animation starts. Recommended to leave as `None` when using NLA tracks.
frameEnd | `float or str` | The frame or timeline marker from on which the animation ends. Recommended to leave as `None` when using NLA tracks.
frameStep | `float` | Number of frames between keyframes
useSteppedInterpolation | `bool` | Should the animation be forced into stepped interpolation. Useful if you are currently blocking out the animation or need a stop motion effect.
optimiseKeys | `bool` | Automatically clean up keyframes which do not contribute anything.

# Animation Describer
Is an object that is used to describe how to bake the animation. It can be set to specific frame range and frame step and can be used to enable specific NLA tracks or bake directly from timeline. It also contains the IDs of nodes, scenes and skins that are to be included in the animation. The object can be created using `create_describer` function from above, or simply using `AnimationDescriber()`.

## add_track
Add NLA track to the describer.
Argument | Type | Description
--- | --- | ---
objAccessor | `tuple[str, str] or str` | Which object the track belongs to, if left as `None` the track will be treated as global.
trackName | `str` | Name of the track.

## add_node
Add node to the animation, without children.
Argument | Type | Description
--- | --- | ---
nodeID | `int` | The ID of the node.

## add_node_hierarchy
Add node to the animation, with children.
Argument | Type | Description
--- | --- | ---
topNodeID | `int` | The ID of the top node.

## add_scene
Add all nodes belonging to the scene.
Argument | Type | Description
--- | --- | ---
sceneID | `int` | The ID of the scene.

## add_skin
Add all nodes belonging to the skin, not including attachments.
Argument | Type | Description
--- | --- | ---
skinID | `int` | The ID of the skin.

## copy
Make a identical shallow copy of this object. This is used internally.