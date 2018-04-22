Each setter method has the same name as the corresponding getter, but prefixed with `$` &mdash; e.g. `row` is a getter, `$row` is the corresponding setter.

Setters return the modified cube; this allows setters to be chained.

A setter takes the same arguments as the corresponding getter, plus one additional argument: the new value for the thing being set. A setter always uses the last argument passed as the new value; this allows getter arguments to be omitted. The default value for each omitted argument is used correctly, even when the new value is passed in an omitted argument's slot.

Notes:

* For the methods in this section that have `0` as the default index, the first row/col/page is used by default even when the corresponding dimension has keys. Similarly, if `-1` is the default, the last row/col/page is used.
Passing `0` or `-1` explicitly for dimensions that have keys will not produce this behavior &mdash; `0` and `-1` will be used as keys.

* The following [[query|Query]] methods are also getters/setters: [[where|Query#method_where]], [[$where|Query#method_set_where]], [[unless|Query#method_unless]], [[$unless|Query#method_set_unless]].

---

### Individual Entries

Get or set a single entry.

When passing indices/keys, the argument can be a 1-entry array or a single index/key.

---

<a name="method_at" href="#method_at">#</a> **at:** `Array.prototype.at(r = 0, c = 0, p = 0)` **--- to do ---**

Returns the entry at row `r`, column `c` and page `p`.

---

<a name="method_set_at" href="#method_set_at">#</a> **$at:** `Array.prototype.$at(r = 0, c = 0, p = 0, val)` **--- to do ---**

Set the corresponding entry (see `at`) to `val`.

Returns the modified cube.

---

<a name="method_pat" href="#method_pat">#</a> **pat:** `Array.prototype.pat(r = 0, c = 0, p = 0)` **--- to do ---**

'permissive-at'. As `at`, but returns `undefined` if any of the given indices/keys are unused (i.e. does not throw an error).

`pat` is faster than `at`.

---

<a name="method_set_pat" href="#method_set_pat">#</a> **$pat:** `Array.prototype.$pat(r = 0, c = 0, p = 0, val)` **--- to do ---**

As `$at`, but returns the unmodified array/cube if any of the given indices/keys are unused (i.e. does not throw an error).

`$pat` is faster than `$at`.

Returns the modified cube.

---

<a name="square_brackets" href="#square_brackets">#</a> **square brackets:** `someCube[index] = val`

Square brackets work as normal when getting/setting entries. `index` is a vector index; neither negative indices nor keys can be used. For example, `x['k']` (or `x.k`) will get property `k` of the array instance rather than use `k` as a row, column or page key to look up an entry.

New properties (entries or otherwise) cannot be added to a cube. Given a cube `x` with 3 entries, setting `x[5] = 99` will not change the cube and will not produce an error. For a non-cube array, `x[5] = 99` will have the standard effect: the length of the array will be increased to 6 and the final entry will be 99. Using square brackets to get a non-existent entry will return `undefined` for both cubes and non-cube arrays.

Square brackets are faster than `at`, `$at`, `pat`, `$pat`.

---

### Multiple Entries

Get or set multiple entries.

When passing indices/keys, the argument can be an array or a single index/key.

---

<a name="method_vec" href="#method_vec">#</a> **vec:** `Array.prototype.vec(i)` **--- to do ---**

Returns a new array (so no keys or labels).

If `i` is omitted, the result has the same entries as the original array. Otherwise, the result contains the entries specified by `i`:

* vector indices: `i` (or each entry of `i`) must be a valid vector index; negative indices count back from the largest valid vector index

* Boolean indices: `i` must have the same number of entries as the original array

Regardless of whether the original array has keys, `i` cannot contain keys since `vec` is based on vector indices rather than rows, columns and pages.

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

Get or set a subcube.

When passing indices/keys, the argument can be an array or a single index/key.

---

<a name="method_row" href="#method_row">#</a> **--- to do ---**<br>
**row:** `Array.prototype.row(j, drop)`<br>
**col:** `Array.prototype.col(j, drop)`<br>
**page:** `Array.prototype.page(j, drop)`

Returns a cube containing the specified rows, columns or pages.

`j` specifies the keys/indices of the rows, columns or pages to get. Alternatively, `j` can contain Boolean indices. In this case, the number of entries of `j` must be equal to the length of the given dimension.

If `drop` is truthy, the returned cube does not contain any keys or labels. Common uses of `drop` are:

* to improve performance

* if the returned cube would otherwise have a duplicate key:
  ```js
  let color = Array.fromObject({red:'#f32', blue:'#12f'});
  color.row(['red','blue','blue']);         //-> duplicate key error
  color.row(['red','blue','blue'], true);   //-> ['#f32','#12f','#12f']
  ```

---

<a name="method_set_row" href="#method_set_row">#</a> **--- to do ---**<br>
**$row:** `Array.prototype.$row(j, wrap, val)`<br>
**$col:** `Array.prototype.$col(j, wrap, val)`<br>
**$page:** `Array.prototype.$page(j, wrap, val)`

Set rows, columns or pages (see `row`, `col` and `page`) to `val`.

`val` is broadcast.

`wrap` is ignored and is only included above for consistency &mdash; setters always take the same arguments as getters plus the new value. In practice, `row`, `col` and `page` are called with two arguments and the method description is effectively `Array.prototype.$row(j, val)`.

Returns the modified cube.

---

<a name="method_piece" href="#method_piece">#</a> **piece:** `Array.prototype.piece(dim = 0, s, f = -1)` **--- to do ---**

Returns a cube containing the slice of the original array from index/key `s` to index/key `f` *inclusive* on dimension `dim`.

`s` and `f` must be a singletons &mdash; an individual index/key or a 1-entry array.

Negative indices can be used as normal.

---

<a name="method_$piece" href="#method_$piece">#</a> **$piece:** `Array.prototype.$piece(dim = 0, s, f = -1, val)` **--- to do ---**

Set the subcube selected by `piece` to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_subcube" href="#method_subcube">#</a> **subcube:** `Array.prototype.subcube(r = null, c = null, p = null)` **--- to do ---**

Returns a cube containing the specified rows (`r`), columns (`c`) and pages (`p`).

`r`, `c` and `p` can be indices/keys or Boolean indices. If e.g. `c` contains Boolean indices, it must have the same number of entries as the original array has columns.

Pass `null` to indicate that all indices/keys of a given dimension should be used.

---

<a name="method_set_subcube" href="#method_set_subcube">#</a> **$subcube:** `Array.prototype.$subcube(r = null, c = null, p = null, val)` **--- to do ---**

Set the corresponding subcube (see `subcube`) to `val`.

`val` is broadcast.

Returns the modified cube.

---

### Shape

---

<a name="method_shape" href="#method_shape">#</a> **shape** `Array.prototype.shape()` **--- to do ---**

Returns a 3-entry array: the number of rows, columns and pages.

---

<a name="method_set_shape" href="#method_set_shape">#</a> **$shape** `Array.prototype.$shape(shp)` **--- to do ---**

Set the shape (see `shape`). The number of entries must not change.

`shp` can be a:

* non-array: the number of rows is set to `shp`; the number of pages is set to `1`; the number of columns is set automatically (to ensure that the number of entries does not change)

* 1-entry array: the number of rows is set to the entry of `shp`; the number of pages is set to `1`; the number of columns is set automatically

* 2-entry array: the number of rows and columns are set to the entries of `shp`; the number of pages is set automatically

* 3-entry array: the number of rows, columns and pages are set to the entries of `shp` 

`shp` (or its entries) are converted to numbers.

`$shape` removes all keys and labels and returns the modified cube.

Returns the modified cube.

---

### Keys and Indices

---

<a name="method_key" href="#method_key">#</a> **key** `Array.prototype.key(dim = 0, j = null)` **--- to do ---**

Returns the keys on dimension `dim` at indices/keys `j` as an array. If the dimension does not have keys, `undefined` is returned.

`j` can be a single index/key or an array. Pass `null` to get all keys on the given dimension.

`key` throws an error if `j` contains an unused index/key.

---

<a name="method_set_key" href="#method_set_key">#</a> **$key** `Array.prototype.$key(dim = 0, j = null, val)` **--- to do ---**

Set selected keys (see `key`) to `val`. `val` should be an array if setting more than one key.

`$key` can be used to change exising keys and to add keys to a dimension.

The new key(s) `val` are converted to strings.

Returns the modified cube.

---

<a name="method_key_at" href="#method_key_at">#</a> **keyAt** `Array.prototype.keyAt(dim = 0, j)` **--- to do ---**

As `key`, but returns the key corresponding to a single index/key `j` (`key` always returns an array).

`j` can be an index/key or a 1-entry array.

---

<a name="method_index" href="#method_index">#</a> **index:** `Array.prototype.index(dim = 0, vi)` **--- to do ---**

If `vi` is omitted, returns an array containing the indices on dimension `dim`.

If passed, `vi` should be a valid vector index of the original array, or an array of valid vector indices. The returned array contains the corresponding indices of the original array on the given dimension. The entries of `vi` are converted to numbers; negative integers are permitted.

---

<a name="method_key_index" href="#method_key_index">#</a> **keyIndex:** `Array.prototype.keyIndex(dim = 0, k)` **--- to do ---**

`k` should be a key of the original array on dimension `dim`, or an array of keys on dimension `dim`. The key(s) are converted to strings.

The returned array contains the indices that correspond to the keys.

---

<a name="method_key_index_at" href="#method_key_index_at">#</a> **keyIndexAt:** `Array.prototype.keyIndexAt(dim = 0, k)` **--- to do ---**

As `keyIndex`, but returns the index corresponding to a single key `k` (`keyIndex` always returns an array).

`k` can be a key or a 1-entry array.

---

### Labels

---

<a name="method_label" href="#method_label">#</a> **label** `Array.prototype.label(dim = 0)` **--- to do ---**

Get label of dimension `dim`. Returns `undefined` if the dimension does not have a label.

---

<a name="method_set_label" href="#method_set_label">#</a> **$label** `Array.prototype.$label(dim = 0, val)` **--- to do ---**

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

<a name="method_delete" href="#method_delete">#</a> **delete** `Array.prototype.delete(dim, what)` **--- to do ---**

Remove the keys and/or label of dimension `dim`.

If `dim` is `undefined` or omitted, `delete` applies to all dimensions.

`what` can be `'key'` or `'label'`. If `what` is omitted, the keys and the label are removed.

Returns the modified cube.

---