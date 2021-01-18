# Selectors

Some actors such as [Tween](Tween), [Track](Track) and [`LogValue`](LogValue) require read and/or write access to values, which is mediated by **selectors**. Selectors inherit from `GMTwerkSelector()`, and implement 3 methods:

- `exists()`: Return whether the value referenced by the selector still exists.
- `get()`: Return the value referenced by the selector.
- `set(val)`: Set the value referenced by the selector, and return the selector itself.

You can either use the selectors that ship with GMTwerk 2 to control common properties, or build your own to control specific properties.

## GMTwerk 2 Selector Helpers

### Single Values

- `InstanceVar(name, <inst>)`: Return an `InstanceVarSelector` pointed at the given instance variable name. If `inst` is not specified, it is assumed to be the `id` of the current instance.
- `GlobalVar(name)`: Return a `GlobalVarSelector` pointed at the given global variable name.
- `StructVar(name, strc)`: Return a `StructVarSelector` pointed at the given variable in the struct.
- `ArrayVar(index, array)`: Return an `ArrayVarSelector` pointed at the given position in the array.
- `DataUnit(data)`: Return a `DataUnitSelector` starting with the given value. It has an internal `data` field that holds the last set value.

### Multiple Values

*Note: When used with tween-, track- or twerk-type actors, the blend kernel should be set to `tb_vector`.*

- `InstanceVec(names[], <inst>)`: Return an `InstanceVecSelector` pointed at the given array of instance variable names. If `inst` is not specified, it is assumed to be the `id` of the current instance.
- `GlobalVec(names[])`: Return a `GlobalVecSelector` pointed at the given array of global variable names.
- `StructVec(names[])`: Return a `StructVecSelector` pointed at the given array of variable names in the struct.

## Example

Tween from complete transparency to full opacity.

### Using Built-in Single-Value Selectors
```
image_alpha = 0;
Tween(InstanceVar("image_alpha"), 1, 1000);
```

### Using Built-in Multiple-Value Selectors
```
image_xscale = 0;
image_yscale = 0;
scale = 1;
Tween(InstanceVec(["image_xscale", "image_yscale"]), InstanceVec(["scale", "scale"]), 1000, ["blend", tb_vector]);
```

### Using a Custom Selector
```
function AlphaSelector(_inst) constructor {
	inst = _inst;

	static exists = function() {
		return instance_exists(inst);
	};

	static get = function() {
		return inst.image_alpha;
	};

	static set = function(val) {
		inst.image_alpha = val;
		return self;
	};
}

function Alpha(inst) {
	return new AlphaSelector(is_undefined(inst) ? id : inst);
}
```

```
Tween(Alpha().set(0), 1)
```
