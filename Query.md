These methods filter, sort or group a dimension of the original array based on their `val` argument:

* If `val` is a (singleton) function, it is passed the original array and the entries of the result are filtered/sorted/grouped.

* Otherwise, the entries of `val` are filtered/sorted/grouped.

Notes:

* Each entry of `val` corresponds to an index of dimension `dim` of the original array &mdash; `val` must have the same number of entries as the length of `dim` except in `group`.

* SAY THAT DIFF TO NORMAL QUERY SINCE ALONG ANY DIM AND MAY BE CUBE

* Use a function for `val` when there is no way of referencing the original array. E.g. for a matrix `x`, `x.where(0, x.col(2).gt(50))` will get the rows where column `2` is greater than 50, but to only consider the first one hundred rows,  use `x.down(0,99).where(0, me => me.col(2).gt(50)`.

Query methods return a new cube.

---

<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(dim = 0, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Get rows, columns or pages (depending on `dim`) where the corresponding values of `val` are truthy.

The order of rows/columns/pages is preserved.

---

<a name="method_order" href="#method_order">#</a> **order:** `Array.prototype.order(dim = 0, val, how = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Order rows, columns or pages (depending on `dim`).

`how` specifies how `val` is sorted &mdash; see [[arrange|Sort#method_arrange]].

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(dim = 0, val, ent = 'subcube')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Group rows, columns or pages (depending on `dim`). For simplicity, the description below focuses on grouping rows &mdash; i.e. `dim` equal to `0`.

`group` partitions the rows of the original array into subcubes. If the original array has _n_ rows, `val` can have:

* _n_ entries: the rows of the original array are grouped into subcubes based on the entries of `val` &mdash; so there is  a subcube for each unique value in `val`. `group` returns a vector with the unique values of `val` (order preserved) as row keys and the subcubes as entries (though see `ent` below).

* _2n_ entries: `val` is split into two 'grouping vectors' and there is a subcube for each pair of unique values from the two grouping vectors. `group` returns a matrix with the unique values of the first grouping vector (order preserved) as row keys, the unique values of the second grouping vector (order preserved) as column keys and the subcubes as entries.

* _3n_ entries: similar to _2n_ entries, but `val` is split into three grouping vectors and `group` returns a cube with row, column and page keys.

As with all query methods, `val` can be a function that is passed the original array. In this case, the result must contain _n_, _2n_ or _3n_ entries.

`ent` specifies what each entry of the returned cube contains:

* `'subcube'`: subcube

* `'count'`: number of rows in the subcube

* function: result of applying the function to the subcube 

Notes:

* Row order is preserved &mdash; rows in a subcube appear in the same order as they do in the original array.

* Uniqueness and equality is based on the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

* `undefined` and `null` cannot be used as keys. If `val` contains `undefined`, the corresponding key of the returned cube is the string `'_undefined_'`. Similarly, `'_null_'` is used for `null`.

* Be careful when grouping columns or pages when `val` has _2n_ or _3n_ entries. For example, to group the columns of a matrix `x` on rows `2` and `4` use: `x.group(1, x.row([2,4]).tp())` &mdash; the transpose (`tp`) is required because `group` uses the vector indices of `val`.

--- 
