# Blend Kernels

Some GMTwerk actors such as [Tween](Tween), [Track](Track), [ShakeTwerk](ShakeTwerk) and [DubstepTwerk](DubstepTwerk) can optionally accept blend kernels to specify special behaviours in the value they operate on.

## Built-In Blend Kernels

- `tb_angle`: The value being interpolated is an angle in degrees. Transition in the closest direction by angle difference, automatically wrapping at the 0-360 point.
- `tb_hsv`: The value being interpolated is a colour. Transition in the closest direction by hue difference, and handle saturation and value linearly and independently.
- `tb_rgb`: The value being interpolated is a colour. Transition red, green and blue linearly and independently.
- `tb_vector`: The value being interpolated is an array of values. This can be used with multi-valued selectors targeting many single values, or single-valued selectors targeting arrays.

## Examples

### Example 1: On click, gradually turn a turret towards the mouse cursor.

Create:
```
targetDirection = image_angle;
StepTrack(InstanceVar("image_angle"), InstanceVar("targetDirection"), 4, ["blend", tb_angle]);
```

Step:
```
if (mouse_check_button_released(mb_left)) {
    targetDirection = point_direction(x, y, mouse_x, mouse_y);
}
```

### Example 2: On mouse hover, change colour from red to purple.

Create:
```
image_blend = c_red;
targetColour = c_red;
ZenosTrack(InstanceVar("image_blend"), InstanceVar("targetColour"), 0.05, ["blend", tb_rgb]);
```
*Note: You can also use `tb_hsv` here, but it will give a different effect.*

Step:
```
targetColour = position_meeting(mouse_x, mouse_y, id) ? c_purple : c_red;
```

## Writing Your Own

You can write your own blend kernel by implementing a script function that takes these 3 arguments:

- `x0`: The starting value (i.e. when `t` is 0)
- `x1`: The target value (i.e. when `t` is 1)
- `t`:
  - **If undefined:** The script function should return an unsigned "distance" between `x0` and `x1`.
  - **If NOT undefined:** The interpolating factor between 0 and 1. This can be thought of as the progress of the animation or transition. The script function should return the interpolated value.
