Notes:

* subcube setters do not change the keys or labels of the calling array

* [[where|Query#method_where]] can also be used to get a subcube

---

<a name="method_subcube" href="#method_subcube">#</a> **subcube:** `Array.prototype.subcube(r = null, c = null, p = null, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Get the specified rows (`r`), columns (`c`) and pages (`p`).

Pass `null` (or `undefined` or omit the argument) to indicate that all indices/keys of a given dimension should be used.

`ret` specifies what to return:

* `'full'`: cube with keys and labels inherited from the calling array

* `'core'`: as `'full'`, but the returned cube does not have keys or labels

* `'array'`: standard array; entries of the selected rows, columns and pages

---

<a name="method_set_subcube" href="#method_set_subcube">#</a> **$subcube:** `Array.prototype.$subcube(r = null, c = null, p = null, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the corresponding subcube (see `subcube`) to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_row" href="#method_row">#</a><br>
**row:** `Array.prototype.row(j, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup><br>
**col:** `Array.prototype.col(j, ret = 'full')`<br>
**page:** `Array.prototype.page(j, ret = 'full')`

* `x.row(j, ret)` is equivalent to `x.subcube(j, null, null, ret)`

* `x.col(j, ret)` is equivalent to `x.subcube(null, j, null, ret)`

* `x.page(j, ret)` is equivalent to `x.subcube(null, null, j, ret)`

---

<a name="method_set_row" href="#method_set_row">#</a><br>
**$row:** `Array.prototype.$row(j, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup><br>
**$col:** `Array.prototype.$col(j, val)`<br>
**$page:** `Array.prototype.$page(j, val)`

* `x.$row(j, val)` is equivalent to `x.$subcube(j, null, null, val)`

* `x.$col(j, val)` is equivalent to `x.$subcube(null, j, null, val)`

* `x.$page(j, val)` is equivalent to `x.$subcube(null, null, j, val)`

---

<a name="method_row_slice" href="#method_row_slice">#</a><br>
**rowSlice:** `Array.prototype.rowSlice(s = null, e = null, ret)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup><br>
**colSlice:** `Array.prototype.colSlice(s = null, e = null, ret)`<br>
**pageSlice:** `Array.prototype.pageSlice(s = null, e = null, ret)`

Get rows, columns or pages from index/key `s` to `e` inclusive.

Pass `null` or `undefined` as `s` or omit `s` to begin from the start of the relevant dimension.

Pass `null` or `undefined` as `e` or omit `e` to finish at the end of the relevant dimension.

`ret` behaves as in `subcube`.

---

<a name="method_set_row_slice" href="#method_set_row_slice">#</a><br>
**$rowSlice:** `Array.prototype.$rowSlice(s = null, e = null, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup><br>
**$colSlice:** `Array.prototype.$colSlice(s = null, e = null, val)`<br>
**$pageSlice:** `Array.prototype.$pageSlice(s = null, e = null, val)`

Set the selected rows, columns or pages (see `rowSlice`, `colSlice` and `pageSlice`) to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_head" href="#method_head">#</a> **head:** `Array.prototype.head(nr = null, nc = null, np = null, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Get the first `nr` rows, `nc` columns and `np` pages.

Each argument should be a non-negative integer. Pass `null`, `undefined` or omit an argument to get all rows/columns/pages.

If a dimension length is less than the corresponding argument, `head` gets all rows/columns/pages (in contrast to methods that are passed indices/keys and throw an error if an index/key does not exist).

`ret` behaves as in `subcube`.

---