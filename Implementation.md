Data-Cube adds 'cube methods' to `Array.prototype`. When a cube method is called, the calling array is converted to a 'cube' by adding properties to the array instance:

```
array instance
    _data_cube   //truthy property of this name indicates a cube (boolean)
    _s           //shape, (3-entry array, integers ≥ 0)
    _k           //keys, (only exists if in use, 3-entry array)
    _l           //labels, (only exists if in use, 3-entry array)
```

The property `_k` only exists if at least one dimension has keys. Each entry of the array `_k` is either `undefined` (the dimension has no keys) or a map. The keys of the map are the keys for the dimension; the values are the corresponding indices.

The property `_l` only exists if at least one dimension has a label. Each entry of the array `_l` is either `undefined` (the dimension has no label) or a non-empty string.

The properties `_data_cube`, `_s`, `_k` and `_l` are manipulated by cube methods and _should not be changed directly_. For performance, these properties are created through assignment so are enumerable. This has few practical implications since 'non-index' array properties are ignored in most cases &mdash; e.g. by native array methods, spread syntax, `for...of` loops and `JSON.stringify`. The new properties _are_ visited by `for...in` loops and included in the result of `Object.keys`, but there is little reason to use these with arrays.

Except for the [[create, copy and convert methods|Create-Copy-and-Convert]], cube methods convert the calling array into a cube before doing anything else. Hence, even if a method throws an error, the calling array will be converted to a cube. Where possible, other mutations to a cube are 'transactional'. For example, when setting multiple entries with a single method call, the method will check that all of the entries exist before changing any of them.

The `length` property of a cube _should not be changed_ since this will leave the actual length different to that implied by the the shape of the cube. Unfortunately, making `length` non-writable for cubes is prohibitively expensive. Native array methods such as `push` and `splice` that mutate the calling array are modified so that a cube is converted back to a standard array before the method is applied. However, it is the responsibility of the user to avoid changing the `length` property of a cube directly or by setting a nonexistent entry using square brackets &mdash; use [[$ent|Get-and-Set-Entries#method_set_ent]] or [[$at|Get-and-Set-Entries#method_set_at]] to catch length changes when setting individual entries.


