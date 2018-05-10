---

<a name="method_cap" href="#method_cap">#</a> **cap:** `Array.prototype.cap(f)` **--- to do ---**

'cube-map'. As the native array method [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), but:

* `cap` returns a cube with the same shape, keys and labels as the original array

* `map` returns a standard array

---

<a name="method_rows" href="#method_rows">#</a><br>
**rows:** `Array.prototype.rows(ret = 'none')`<br>
**cols:** `Array.prototype.cols(ret = 'none')`<br>
**pages:** `Array.prototype.pages(ret = 'none')`

Returns a generator for the given dimension that can be used with for-of loops, spread syntax etc.

`ret` specifies what to return each iteration:

* `'none'`: current index/key

* `'full'`, `'core'` or `'array'`: 2-entry array containing the current index/key and the corresponding subcube: the cube that [[row|Getters-and-Setters#method_row]], [[col|Getters-and-Setters#method_row]], or [[page|Getters-and-Setters#method_row]] would return if passed the current index/key and `ret`

The indices/keys and subcubes yielded by the generator are based on the shape, indices/keys and labels of the original array when `rows`, `cols` or `pages` was called. In contrast, the generator does not copy the entries of the original array &mdash; if still-to-be-visited entries of the original array are changed inside a for-of loop, the new values will be used.

---