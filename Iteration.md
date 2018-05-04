---

<a name="method_cap" href="#method_cap">#</a> **cap:** `Array.prototype.cap(f)` **--- to do ---**

'cube-map'. As the native array method [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), but:

* `cap` returns a cube with the same shape, keys and labels as the original array

* `map` returns a standard array

---

<a name="method_dim" href="#method_dim">#</a> **dim:** `Array.prototype.dim(d = 0, ret = 'full')` **--- to do ---**

Returns an iterator for dimension `d` that can be used with for-of loops, spread syntax etc.

`ret` specifies what to return each iteration:

* `'none'`: current index/key only

* otherwise: 2-entry array containing the current index/key and the corresponding subcube: the current index/key and `ret` are passed to [[row|Getters-and-Setters#method_row]], [[col|Getters-and-Setters#method_row]], or [[page|Getters-and-Setters#method_row]] (depending on `d`)

The returned iterator is associated with the indices/keys of dimension `d` at the time `dim` is called.
 
---