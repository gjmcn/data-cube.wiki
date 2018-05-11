Note: the following [[query|Query]] methods are also subcube getters/setters: [[where|Query#method_where]], [[$where|Query#method_set_where]], [[unless|Query#method_unless]], [[$unless|Query#method_set_unless]].

---

<a name="method_subcube" href="#method_subcube">#</a> **subcube:** `Array.prototype.subcube(r = null, c = null, p = null, ret = 'full')` **--- to do ---**

Get the specified rows (`r`), columns (`c`) and pages (`p`).

Pass `null` (or `undefined` or omit the argument) to indicate that all indices/keys of a given dimension should be used.

`ret` specifies what to return:

* `'full'`: cube with keys and labels 'inherited' from the original array

* `'core'`: as `'full'`, but the returned cube does not have keys or labels

* `'array'`: standard array; entries of the selected rows, columns or pages

---

<a name="method_set_subcube" href="#method_set_subcube">#</a> **$subcube:** `Array.prototype.$subcube(r = null, c = null, p = null, val)` **--- to do ---**

Set the corresponding subcube (see `subcube`) to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_row" href="#method_row">#</a> **--- to do ---**<br>
**row:** `Array.prototype.row(j, ret = 'full')`<br>
**col:** `Array.prototype.col(j, ret = 'full')`<br>
**page:** `Array.prototype.page(j, ret = 'full')`

* `x.row(j, ret)` is equivalent to `x.sc(j, null, null, ret)`

* `x.col(j, ret)` is equivalent to `x.sc(null, j, null, ret)`

* `x.page(j, ret)` is equivalent to `x.sc(null, null, j, ret)`

---

<a name="method_set_row" href="#method_set_row">#</a> **--- to do ---**<br>
**$row:** `Array.prototype.$row(j, ret, val)`<br>
**$col:** `Array.prototype.$col(j, ret, val)`<br>
**$page:** `Array.prototype.$page(j, ret, val)`

* `x.$row(j, val)` is equivalent to `x.$sc(j, null, null, val)`

* `x.$col(j, val)` is equivalent to `x.$sc(null, j, null, val)`

* `x.$page(j, val)` is equivalent to `x.$sc(null, null, j, val)`

---

<a name="method_down" href="#method_down">#</a> **--- to do ---**<br>
**down:** `Array.prototype.down(s = null, e = null, ret)`<br>
**along:** `Array.prototype.along(s = null, e = null, ret)`<br>
**back:** `Array.prototype.back(s = null, e = null, ret)`

Get rows (`down`), columns (`along`) or pages (`back`) from index/key `s` to `e` inclusive.

Pass `null` or `undefined` as `s` or omit `s` to begin from the start of the relevant dimension.

Pass `null` or `undefined` as `e` or omit `e` to finish at the end of the relevant dimension.

`ret` behaves as in `sc`.

---

<a name="method_set_down" href="#method_set_down">#</a> **--- to do ---**<br>
**$down:** `Array.prototype.$down(s = null, e = null, val)`<br>
**$along:** `Array.prototype.$along(s = null = null, e, val)`<br>
**$back:** `Array.prototype.$back(s = null = null, e, val)`

Set the selected rows, columns or pages (see `down`, `along` and `back`) to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_head" href="#method_head">#</a> **head:** `Array.prototype.head(nr = null, nc = null, np = null, ret = 'full')` **--- to do ---**

Get the first `nr` rows, `nc` columns and `np` pages.

Each argument should be a non-negative integer. Pass `null`, `undefined` or omit an argument to get all rows/columns/pages.

If a dimension length is less than the corresponding argument, `head` gets all rows/columns/pages (in contrast to methods that are passed indices/keys and throw an error if an index/key does not exist).

`ret` behaves as in `sc`.

---