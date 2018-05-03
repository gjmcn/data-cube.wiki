To enable writing code such as `[5,6,7,8].$shape(2)`, we add methods to the array prototype rather than creating a subclass (which is problematic with JavaScript arrays anyway). Standard arrays behave as normal: any native array method can be used (including methods that mutate the array such as `push`, `pop` and `splice`) and the number of entries is not fixed. When a cube method is called, the array is converted to a cube. This involves adding properties to the array instance:

```
array instance
    _data_cube   //truthy property of this name indicates a cube (boolean)
    _s           //shape, (3-entry array, integers ≥ 0)
    _k           //keys, (only exists if in use, 3-entry array)
    _l           //labels, (only exists if in use, 3-entry array)
```

The added properties are non-enumerable and non-writable. Furthermore,  `_data_cube` and `_s` are non-configurable. The entries of `_s`, `_k` and `_l` should only be changed via cube methods, not directly.

The property `_k` only exists if at least one dimension has keys. Each entry of the array `_k` is either `undefined` (the dimension has no keys) or a map. The keys of the map are the keys for the given dimension; the values are the corresponding indices.

The property `_l` only exists if at least one dimension has a label. Each entry of the array `_l` is either `undefined` (the dimension has no label) or a non-empty string.

Once an array has been converted to a cube, the `length` property is made non-writable. Native array methods that are not compatible with cubes (such as `push`, `pop` and `splice`) are modified: they behave as normal when called from a standard array, but throw an error when called from a cube.