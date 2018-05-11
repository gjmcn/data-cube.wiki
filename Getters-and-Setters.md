Note: the following [[query|Query]] methods are also getters/setters: [[where|Query#method_where]], [[$where|Query#method_set_where]], [[unless|Query#method_unless]], [[$unless|Query#method_set_unless]].

---

### Individual Entries

---

<a name="method_at" href="#method_at">#</a> **at:** `Array.prototype.at(r = null, c = null, p = null)` **--- to do ---**

Returns the entry at row `r`, column `c` and page `p`.

Pass `null` (or `undefined` or omit the argument) to specify the first row/column/page, regardless of whether the corresponding dimension has indices or keys.

---

<a name="method_set_at" href="#method_set_at">#</a> **$at:** `Array.prototype.$at(r = null, c = null, p = null, val)` **--- to do ---**

Set the corresponding entry (see `at`) to `val`.

Returns the modified cube.

---

<a name="method_at_" href="#method_at_">#</a> **at_:** `Array.prototype.at_(r = null, c = null, p = null)` **--- to do ---**

As `at`, but:

* all arguments are indices

* 1-entry array arguments are not 'unwrapped' &mdash; `x.at_([7])` will not get entry `7`

* does not check indices are valid &mdash; if passed an invalid index, `at_` returns the wrong value (`undefined` if the vector index corresponding to `r`, `c` and `p` is out of bounds) rather than throwing an error

* faster than `at`

---

<a name="method_set_at_" href="#method_set_at_">#</a> **$at_:** `Array.prototype.$at_)(r = null, c = null, p = null, val)` **--- to do ---**

Set the corresponding entry (see `at_`) to `val`.

Does nothing if the vector index corresponding to `r`, `c` and `p` is out of bounds.

`$at_` is faster than `$at`.

Returns the modified cube.

---

<a name="square_brackets" href="#square_brackets">#</a> **square brackets**

Square brackets work as normal when getting/setting entries: a (non-negative) vector index is used; keys cannot be used &mdash; `x['k']` (or `x.k`) will get property `k` of the array instance rather than use `k` as a row, column or page key to look up an entry. Also, singletons that are 1-entry arrays are not unwrapped &mdash; `x[7]` and `x[[7]]` are not equivalent.

New entries cannot be added to a cube. Given a cube `x` with 3 entries, setting `x[5] = 99` will not change the cube and will not produce an error. For a non-cube array, `x[5] = 99` will have the standard effect: the length of the array will be increased to 6 and the final entry will be 99. Using square brackets to get a non-existent entry will return `undefined` for both cubes and non-cube arrays.

New non-entry properties can be added to a cube. For example, `x['a'] = 99` (or `x.a = 99`) will work as normal. 

Square brackets are faster than `at`, `$at`, `at_`, and `$at_`.

---

### Multiple Entries

---

<a name="method_vec" href="#method_vec">#</a> **vec:** `Array.prototype.vec(i)` **--- to do ---**

Returns a new array (so no keys or labels).

If `i` is omitted, the result has the same entries as the original array. Otherwise, the result contains the entries specified by `i`.

`i` (or each entry of `i`) must be a valid vector index; negative indices count back from the largest valid vector index. Regardless of whether the original array has keys, `i` cannot contain keys since `vec` is based on vector indices rather than rows, columns and pages.

---

<a name="method_set_vec" href="#method_set_vec">#</a> **$vec:** `Array.prototype.$vec(i, val)` **--- to do ---**

Set the entries that would be selected by `vec`.

`val` is broadcast.

Note that `$vec` can be used to set every entry of a cube without affecting its shape, keys or labels. E.g. `x.$vec(5)`.

Returns the modified cube.

---

<a name="method_mat" href="#method_mat">#</a> **mat:** `Array.prototype.mat(r = 0, c = 0, p = 0)` **--- to do ---**

'multi-at'. Returns a new array (so no keys or labels) containing the entries of the original array at the given row (`r`), column (`c`) and page (`p`) indices/keys.

Arguments are broadcast to the length of the longest argument.

---

<a name="method_set_mat" href="#method_set_mat">#</a> **$mat:** `Array.prototype.$mat(r = 0, c = 0, p = 0, val)` **--- to do ---**

Set the entries that would be selected by `mat`.

`val` is broadcast.

Returns the modified cube.

---

### Subcubes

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

Each arguments should be a non-negative integer. Pass `null` to return all rows/columns/pages.

If a dimension length is less than the corresponding argument, all rows/columns/pages are returned (in contrast to methods that are passed indices or keys and throw an error if any do not exist).

`ret` behaves as in `sc`.

---

### Shape

---

<a name="method_shape" href="#method_shape">#</a> **shape** `Array.prototype.shape()`

Returns a 3-entry array: the number of rows, columns and pages.

---

<a name="method_set_shape" href="#method_set_shape">#</a> **$shape** `Array.prototype.$shape(shp)`

Set the shape (see `shape`). The number of entries must not change.

`shp` can be:

* omitted (or `undefined`): the number of rows is set to the number of entries; the number of columns and number of pages are set to `1`

* a singleton: the number of rows is set to the value of `shp`; the number of pages is set to `1`; the number of columns is set automatically (to ensure that the number of entries does not change)

* 2-entry array: the number of rows and columns are set to the entries of `shp`; the number of pages is set automatically

* 3-entry array: the number of rows, columns and pages are set to the entries of `shp` 

`$shape` removes all keys and labels and returns the modified cube.

---

### Keys and Labels

---

<a name="method_key" href="#method_key">#</a> **key** `Array.prototype.key(dim = 0)`

Returns an array containing the keys on dimension `dim`. The keys are in the same order as in the original array.

Returns `undefined` if dimension `dim` does not have keys.

---

<a name="method_set_key" href="#method_set_key">#</a> **$key** `Array.prototype.$key(dim = 0, val)`

Set keys on dimension `dim` to `val`.

Returns the modified cube.

---

<a name="method_label" href="#method_label">#</a> **label** `Array.prototype.label(dim = 0)`

Get label of dimension `dim`. Returns `undefined` if the dimension does not have a label.

---

<a name="method_set_label" href="#method_set_label">#</a> **$label** `Array.prototype.$label(dim = 0, val)`

Set label of dimension `dim` to `val`.

Returns the modified cube.

---

### Other

---

<a name="method_diag" href="#method_diag">#</a> **diag:** `Array.prototype.diag()` **--- to do ---**

Get main diagonal.

Returns a new cube.

---

<a name="method_set_diag" href="#method_set_diag">#</a> **$diag:** `Array.prototype.$diag(val)` **--- to do ---**

Set main diagonal to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_remove" href="#method_remove">#</a> **remove** `Array.prototype.remove(dim, what)` **--- to do ---**

Remove the keys and/or label of dimension `dim`.

Both arguments must be singletons.

If `dim` is `undefined` or omitted, `remove` applies to all dimensions.

`what` can be `'key'` or `'label'`. If `what` is omitted, the keys and the label are removed.

Returns the modified cube.

---