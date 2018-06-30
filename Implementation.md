DataCube adds new 'cube' methods to `Array.prototype`. When a cube method is called, the calling array is converted to a cube by adding properties to the array instance:

```
array instance
    _data_cube   //truthy property of this name indicates a cube (boolean)
    _s           //shape, (3-entry array, integers ≥ 0)
    _k           //keys, (only exists if in use, 3-entry array)
    _l           //labels, (only exists if in use, 3-entry array)
```

The property `_k` only exists if at least one dimension has keys. Each entry of the array `_k` is either `undefined` (the dimension has no keys) or a map. The keys of the map are the keys for the given dimension; the values are the corresponding indices.

The property `_l` only exists if at least one dimension has a label. Each entry of the array `_l` is either `undefined` (the dimension has no label) or a non-empty string.

The `length` property of a cube _should not be changed_. Native array methods that mutate the calling array (e.g. `push` and `splice`) throw an error if called on a cube. However, `length` can still be changed explicitly (don't do it!) since making `length` non-writable with `Object.defineProperty` is prohibitively expensive.

The properties `_data_cube`, `_s`, `_k` and `_l` _should not be used directly_. For performance, these properties are created through assignment so are enumerable. This has few practical implications since 'non-index' properties are ignored 'where they should be' &mdash; for example, by native array methods, spread syntax, for-of loops and `JSON.stringify`. For


 implicationsimplications i




The `length` of a cube should _not_ be changed &mdash; the resulting cube is changed the number of entries will not should not be changed since this 


Native 'mutator' methods such as `pus`


The added properties are non-enumerable. Furthermore, `_data_cube` is non-writable and non-configurable; `_s` is non-configurable.

Once an array has been converted to a cube, the `length` property is made non-writable.

Native array methods that are not compatible with cubes (such as `push`, `pop` and `splice`) are modified: they behave as normal when called from a standard array, but throw an error when called from a cube.