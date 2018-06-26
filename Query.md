---

<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(dim = 0, val = this)`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Select rows, columns or pages (depending on `dim`) where the corresponding entry of `val` is truthy. The order of rows/columns/pages is preserved.

`val` must have the same number of entries as the length of dimension `dim` on the original array. If `val` is omitted, the original array is used. For example, if `x` is a vector, `x.where()` returns the truthy values of `x` while retaining keys and labels &mdash; unlike e.g. `x.filter(v => v)`.

Notes:

* `val` can only be omitted when the original array is a vector &mdash; or a 'row-vector' or a 'page vector' depending on `dim`.

* `val` must be omitted for the original array to be used. If `undefined` is passed (which is equivalent to `[undefined]`) it is taken as the actual value of `val`.

Returns a new cube.

---

<a name="method_by" href="#method_by">#</a> **by:** `Array.prototype.by(dim = 0, val, how = 'unicode')`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Order rows, columns or pages (depending on `dim`) by ordering the corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array.

`how` specifies how `val` is sorted &mdash; see [[order|Basic#method_order]].

Returns a new cube.

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(dim = 0, val, ret = 'full', f)`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Group rows, columns or pages (depending on `dim`) based on corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array. Entries of `val` are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

`group` returns a new cube: a vector with the unique values of `val` (order preserved) as row keys. Each entry of the vector is a subcube of the original array with rows (or columns or pages) whose corresponding entries of `val` are the same.

`ret` specifies the type of subcube to use for the entries of the returned vector: `'full'`, `'core'` or `'array'` (see [[subcube|Get-and-Set-Subcubes#subcube]]).

If passed, the function `f` is called on each subcube. The function is passed the subcube, the corresponding value of `val` and the original array. The vector returned by `group` contains the values returned by `f` instead of the subcubes.

Note: `undefined` and `null` cannot be used as keys. If `val` contains `undefined`, the corresponding row key of the returned vector is the string `'_undefined_'`. Similarly, `'_null_'` is used for `null`.

--- 
