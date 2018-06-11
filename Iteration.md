
---

<a name="method_rows" href="#method_rows">#</a><br>
**rows:** `Array.prototype.rows(ret = 'none')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup><br>
**cols:** `Array.prototype.cols(ret = 'none')`<br>
**pages:** `Array.prototype.pages(ret = 'none')`

Returns a generator for the given dimension that can be used with for-of loops, spread syntax etc.

`ret` specifies what to return each iteration:

* `'none'`: current index/key

* `'full'`, `'core'` or `'array'`: 2-entry array containing the current index/key and the corresponding subcube: the cube that [[row|Get-and-Set-Subcubes#method_row]], [[col|Get-and-Set-Subcubes#method_row]], or [[page|Get-and-Set-Subcubes#method_row]] would return if passed the current index/key and `ret`

The indices/keys and subcubes yielded by the generator are based on the shape, indices/keys and labels of the original array when `rows`, `cols` or `pages` was called. In contrast, the generator does not copy the entries of the original array &mdash; if still-to-be-visited entries of the original array are changed inside a for-of loop, the new values will be used.

---