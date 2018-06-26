---

<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(dim = 0, val, ret = 'full')`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Select rows, columns or pages (depending on `dim`) where corresponding entry of `val` is truthy.

`val` must have the same number of entries as the length of dimension `dim` on the original array.

`ret` specifies what to return:

* `'full'`, `'core'` or `'array'`: subcube of the original array &mdash; see [[subcube|Get-and-Set-Subcubes#subcube]] for the meanings of `'full'`, `'core'` and `'array'`.

* `'count'`: number of selected rows, columns or pages.

* `'posn'`: array containing the indices/keys of selected rows, columns or pages.

---

<a name="method_order" href="#method_order">#</a> **order:** `Array.prototype.order(dim = 0, val, how = 'string-asc')`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Order rows, columns or pages (depending on `dim`) by ordering the corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array.

`how` specifies how `val` is ordered &mdash; see [[order|Basic#method_order]].

Returns a new cube.

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(dim = 0, val, ret = 'full', f)`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Group rows, columns or pages (depending on `dim`) based on corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array. Entries of `val` are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

`group` returns a new cube: a vector where the row keys are the unique value of `val`. `ret` specifies what each entry of the vector will contain:

* `'full'`, `'core'` or `'array'`: subcube of the original array with rows (or columns or pages) whose corresponding entries of `val` are the same. See [[subcube|Get-and-Set-Subcubes#subcube]] for the meanings of `'full'`, `'core'` and `'array'`.

* `count`: number of rows, columns or pages in each group.

If passed, the function `f` is called for each group. The function is passed the subcube/count for the group (depending on `ret`), the corresponding value of `val` and the original array. The cube returned by `group` contains the values returned by `f` instead of the subcubes/counts.

--- 
