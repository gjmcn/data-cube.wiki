---

### Individual Entries

---

<a name="method_at" href="#method_at">#</a> **at:** `Array.prototype.at(r = null, c = null, p = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns the entry at row `r`, column `c` and page `p`.

Pass `null` (or `undefined` or omit the argument) to specify the first row/column/page, regardless of whether the corresponding dimension has indices or keys.

---

<a name="method_set_at" href="#method_set_at">#</a> **$at:** `Array.prototype.$at(r = null, c = null, p = null, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the corresponding entry (see `at`) to `val`.

Returns the modified cube.

---

<a name="square_brackets" href="#square_brackets">#</a> **square brackets**

Square brackets work as normal when getting an entry: a (non-negative) vector index is used; keys cannot be used &mdash; `x['k']` (or `x.k`) will get property `k` of the array instance rather than use `k` as a row, column or page key to look up an entry. Also, singletons that are 1-entry arrays are _not_ unwrapped &mdash; `x[7]` and `x[[7]]` are not equivalent. Using square brackets to get a non-existent entry/property will return `undefined` for both cubes and standard arrays.

New entries cannot be added to a cube. Given a cube `x` with 3 entries, setting `x[5] = 99` will not change the cube and will not produce an error. For a standard array, `x[5] = 99` will have the standard effect: the length of the array will be increased to 6 and the final entry will be 99. 

New non-entry properties can be added to a cube or a standard array. For example, `x['k'] = 99` (or `x.k = 99`) will work as normal. 

---

### Multiple Entries

---

<a name="method_vec" href="#method_vec">#</a> **vec:** `Array.prototype.vec(i = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Get the entries specified by `i`.

`i` (or each entry of `i`) must be a valid vector index; negative indices count back from the largest valid vector index. Regardless of whether the calling array has keys, `i` cannot contain keys since `vec` is based on vector indices rather than rows, columns and pages.

Pass `null` (or `undefined` or omit the argument) to get all entries in the same order as they appear in the calling array.

Returns a new array.

---

<a name="method_set_vec" href="#method_set_vec">#</a> **$vec:** `Array.prototype.$vec(i = null, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the selected entries (see `vec`) to `val`.

`val` is broadcast.

Note that `$vec` can be used to set every entry of a cube without affecting its shape, keys or labels. E.g. `x.$vec(5)`.

Returns the modified cube.

---

<a name="method_rcp" href="#method_rcp">#</a> **rcp:** `Array.prototype.rcp(r = null, c = null, p = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Get the entries that correspond to the given row (`r`), column (`c`) and page (`p`) indices/keys.

Omit an argument (or pass `null` or `undefined`) to use the first row/column/page.

All arguments are broadcast.

Returns a new array.

---

<a name="method_set_rcp" href="#method_set_rcp">#</a> **$rcp:** `Array.prototype.$rcp(r = null, c = null, p = null, val)` &emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Set the selected entries (see `rcp`) to `val`.

All arguments are broadcast &mdash; though if `r`, `c` and `p` are all singletons, `val` must also be a singleton.

Returns the modified cube.

---
