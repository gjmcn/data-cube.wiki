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
