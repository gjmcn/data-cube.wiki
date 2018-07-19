---

### Individual Entry

---

<a name="method_ent" href="#method_ent">#</a> **ent:** `Array.prototype.ent(i)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns the entry at vector index `i`.

A negative index counts back from the largest valid vector index.

---

<a name="method_set_ent" href="#method_set_ent">#</a> **$ent:** `Array.prototype.$ent(i, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the selected entry (see `ent`) to `val`.

Returns the modified cube.

---

<a name="method_at" href="#method_at">#</a> **at:** `Array.prototype.at(r = null, c = null, p = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns the entry at row `r`, column `c` and page `p`.

Pass `null` (or `undefined` or omit the argument) to specify the first row/column/page, regardless of whether the corresponding dimension has indices or keys.

---

<a name="method_set_at" href="#method_set_at">#</a> **$at:** `Array.prototype.$at(r = null, c = null, p = null, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the corresponding entry (see `at`) to `val`.

Returns the modified cube.

---

### Multiple Entries

---

<a name="method_vec" href="#method_vec">#</a> **vec:** `Array.prototype.vec(i = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Get the entries at the vector indices `i`.

Negative indices count back from the largest valid vector index. 

Pass `null` (or `undefined` or omit the argument) to get all entries in the same order as they appear in the calling array.

Returns a new array.

---

<a name="method_set_vec" href="#method_set_vec">#</a> **$vec:** `Array.prototype.$vec(i = null, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the selected entries (see `vec`) to `val`.

`val` is broadcast.

Note that `$vec` can be used to set every entry of a cube without affecting its shape, keys or labels. E.g. `x.$vec(null, y)`.

Returns the modified cube.

---

<a name="method_rcp" href="#method_rcp">#</a> **rcp:** `Array.prototype.rcp(r = null, c = null, p = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Get the entries that correspond to the given row (`r`), column (`c`) and page (`p`) indices/keys.

Omit an argument (or pass `null` or `undefined`) to use the first row/column/page.

All arguments are broadcast.

Returns a new array.

---

<a name="method_set_rcp" href="#method_set_rcp">#</a> **$rcp:** `Array.prototype.$rcp(r = null, c = null, p = null, val)` &emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Set the selected entries (see `rcp`) to `val`.

All arguments are broadcast &mdash; though if `r`, `c` and `p` are all singletons, `val` must also be a singleton.

Returns the modified cube.

---
