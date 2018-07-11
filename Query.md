<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(dim = 0, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Select rows (or columns or pages depending on `dim`) based on `val`. The order of rows/columns/pages is preserved.

Let _n_ be the length of dimension `dim` on the original array:

* if `val` is a (singleton) function, it is passed the original array; the result must have _n_ entries

* otherwise, `val` must have _n_ entries

`where` returns a new cube containing the rows (or columns or pages) of the original array where the corresponding entries of `val` (or the result of `val` if it is a function) are truthy.

Note: use a function for `val` when there is no way of referencing the original array. E.g. for a matrix `x`, `x.where(0, x.col(2).gt(50))` will get the rows where column `2` is greater than 20, but to only consider the first one hundred rows,  only, we could do `x.down(0,99).where(0, me => me.col(2).gt(50)`.

---