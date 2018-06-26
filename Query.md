**To keep the descriptions simple, only row-based methods are discussed. Their behavior generalizes to other dimensions intuitively.**

---

<a name="method_row_where" href="#method_row_where">#</a><br>
**rowWhere:** `Array.prototype.rowWhere(val)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colWhere:** `Array.prototype.colWhere(val)`<br>
**pageWhere:** `Array.prototype.pageWhere(val)`<br>

Select rows where the corresponding entry of `val` is truthy. The order of rows is preserved.

`val` must have the same number of entries as the original array has rows.

Returns a new cube.

Note: If `x` is a vector, `x.rowWhere(x)` returns the truthy values of `x`. Furthermore, the returned cube inherits the keys and labels of the original array &mdash; unlike e.g. `x.filter(v => v)`.

---

<a name="method_row_by" href="#method_row_by">#</a><br>
**rowBy:** `Array.prototype.rowBy(val, how = 'unicode')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colBy:** `Array.prototype.colBy(val, how = 'unicode')`<br>
**pageBy:** `Array.prototype.pageBy(val, how = 'unicode')`<br>

Order rows by ordering the corresponding entries of `val`.

`val` must have the same number of entries as the original array has rows.

`how` specifies how `val` is sorted &mdash; see [[order|Basic#method_order]].

Returns a new cube.

---

<a name="method_row_group" href="#method_row_group">#</a><br>
**rowGroup:** `Array.prototype.rowGroup(val, ret = 'full', f)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colGroup:** `Array.prototype.colGroup(val, ret = 'full', f)`<br>
**pageGroup:** `Array.prototype.pageGroup(val, ret = 'full', f)`<br>

Group rows based on the corresponding entries of `val`.

`val` must have the same number of entries as the original array has rows. Entries of `val` are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

`group` returns a new cube: a vector with the unique values of `val` (order preserved) as row keys. Each entry of the vector is a subcube of the original array with rows whose corresponding entries of `val` are the same.

`ret` specifies the type of subcube to use for the entries of the returned vector: `'full'`, `'core'` or `'array'` (see [[subcube|Get-and-Set-Subcubes#subcube]]).

If passed, the function `f` is called on each subcube. The function is passed the subcube, the corresponding value of `val` and the original array. The vector returned by `group` contains the values returned by `f` instead of the subcubes.

Note: `undefined` and `null` cannot be used as keys. If `val` contains `undefined`, the corresponding row key of the returned vector is the string `'_undefined_'`. Similarly, `'_null_'` is used for `null`.

--- 
