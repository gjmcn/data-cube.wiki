---

<a name="method_row_where" href="#method_row_where">#</a><br>
**rowWhere:** `Array.prototype.rowWhere(val, ret = 'full')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colWhere:** `Array.prototype.colWhere(val, ret = 'full')`<br>
**pageWhere:** `Array.prototype.pageWhere(val, ret = 'full')`

Return rows (or columns or pages) where corresponding entry of `val` is truthy.

`val` must have the same number of entries as the original array has rows (or columns or pages).

`ret` specifies what to return. `ret` can take the value `full`, `cores` or `array` &mdash; see [[subcube|Get-and-Set-Subcubes#subcube]].

Returns a new cube.

---

<a name="method_row_order" href="#method_row_order">#</a><br>
**rowOrder:** `Array.prototype.rowOrder(val, how = 'string-asc')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colOrder:** `Array.prototype.colOrder(val, how = 'string-asc')`<br>
**pageOrder:** `Array.prototype.pageOrder(val, how = 'string-asc')`

Order rows (or columns or pages) by ordering the corresponding entries of `val`.

`val` must have the same number of entries as the original array has rows (or columns or pages).

`how` specifies how `val` is ordered &mdash; see [[order|Basic#method_order]].

Returns a new cube.

---

<a name="method_row_group" href="#method_row_group">#</a><br>
**rowGroup:** `Array.prototype.rowGroup(val, ret = 'full', f)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colGroup:** `Array.prototype.colGroup(val, ret = 'full', f)`<br>
**pageGroup:** `Array.prototype.pageGroup(val, ret = 'full', f)`

Group rows (or columns or pages) based on corresponding entries of `val`.

`val` must have the same number of entries as the original array has rows (or columns or pages). Entries of `val` are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

`ret` specifies what to return:

* `full`, `core` or `array`: each entry of the returned cube is itself a subcube of the original array with rows (or columns or pages) whose corresponding entries of `val` are the same. See [[subcube|Get-and-Set-Subcubes#subcube]] for the meanings of `full`, `core` or `array`.

* `count`: the number of rows (or columns or pages) in each group.

If passed, the function `f` is called for each group. The function is passed the subcube/count for the group (depending on `ret`), the corresponding value of `val` and the original array. The returned value is used to represent the group instead of the subcube/count.

Returns a new cube.

--- 
