To enable writing code such as `[5,6,7,8].$shape(2)`, we add methods to the array prototype rather than creating a subclass (which is problematic with JavaScript arrays anyway). Standard arrays behave as normal: any native array method can be used (including methods that mutate the array such as `push`, `pop` and `splice`) and the number of entries is not fixed. When a cube method is called, the array is converted to a cube. This involves adding a `_d_c_` property to the array:

```
array instance
└───_d_c_  //truthy property of this name indicates a cube (map)
│   │   r  //number of rows (integer ≥ 0)
│   │   c  //number of columns (integer ≥ 0)
│   │   p  //number of pages (integer ≥ 0)
│   │
│   └───e //extras, only exists when in use (map)
│       │   rk  //row keys (map)
│       │   ck  //column keys (map)
│       │   pk  //page keys (map)
│       │   rl  //row label (string)
│       │   cl  //column label (string)
│       │   pl  //page label (string)
```

The key `e` only exists if at least one 'extra' is in use. The extras map only has keys for the extras that are in use.

If a cube has e.g. row keys, the keys of the map `rk` are the row keys of the cube and the values are the corresponding row indices.

Once an array has been converted to a cube, the `length` property is made non-writable. Native array methods that are not compatible with cubes (such as `push`, `pop` and `splice`) are modified: they behave as normal when called from a standard array, but throw an error when called from a cube.