---

<a name="method_flip" href="#method_flip">#</a> **flip:** `Array.prototype.flip(dim = 0)`
&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Reverse the order of dimension `dim`.

Returns a new cube.
 
---

<a name="method_roll" href="#method_roll">#</a> **roll:** `Array.prototype.roll(dim = 0, shift = 1)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Circular shift dimension `dim` by `shift`. Use a negative `shift` to shift backwards.

Returns a new cube.

---

<a name="method_shuffle" href="#method_shuffle">#</a> **shuffle:** `Array.prototype.shuffle(dim = 0, n = null)`
&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Shuffle dimension `dim`.

`n` is the number of rows (or columns or pages depending on `dim`) in the returned cube. Omit `n` (or pass `undefined` or `null`) to get all rows; pass a number to 'sample without replacement'.

Returns a new cube.

---

<a name="method_sample" href="#method_sample">#</a> **sample:** `Array.prototype.sample(dim = 0, n = 1, prob = null)`
&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Sample `n` rows (or columns or pages depending on `dim`) with replacement.

If `prob` is omitted (or `undefined` or `null`), each row is chosen with equal probability. Otherwise, `prob` specifies the probability of each row. The entries of `prob` must be non-negative and finite, but need not sum to 1 (`sample` will normalize them).

Returns a new cube.

Note: the returned cube does not have keys or a label on dimension `dim`.

---

<a name="method_squeeze" href="#method_squeeze">#</a> **squeeze:** `Array.prototype.squeeze()`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Move dimensions of length greater than 1 'to the front'.

Returns a new cube.

---

<a name="method_tp" href="#method_tp">#</a> **tp:** `Array.prototype.tp(perm = [1,0,2])`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Transpose.

`perm` should be a permutation of `0`, `1` and `2` that specifies how the dimensions should be rearranged. The default `[1,0,2]` corresponds to swapping the rows and columns.

Returns a new cube.

---

<a name="method_has_key" href="#method_has_key">#</a> **hasKey:** `Array.prototype.hasKey(dim = 0, k)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

If `k` is omitted, returns `true` if the original array has keys on dimension `dim`, otherwise returns `false`.

If `k` is passed, `hasKey` returns `true` if the original array has the key `k` on dimension `dim`, otherwise `hasKey` returns `false` &mdash; including when the dimension `dim` does not have keys.

`k` must be a singleton. `hasKey` cannot be used to test multiple keys; use e.g. `['a','b'].map(k => x.hasKey(0,k))` or `['a','b'].in(x.key())`.

---

<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(dim = 0, val = <original array>)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Select rows (or columns or pages depending on `dim`) where the corresponding entry of `val` is truthy. The order of rows/columns/pages is preserved.

`val` must have the same number of entries as the length of dimension `dim` on the original array.

By default, `val` is the original array:

* For a vector `x`, `x.where()` returns the truthy values of `x`. Furthermore, the returned cube inherits the keys and labels of the original array &mdash; unlike e.g. `x.filter(v => v)`.

* The default behavior is only useful when all dimensions of the original array except `dim` have length `1`.

* The default behavior is only used when `val` is omitted. If `undefined` is passed (which is equivalent to `[undefined]`), it is taken to be the actual value of `val`.

Returns a new cube.

---

<a name="method_which" href="#method_which">#</a> **which:** `Array.prototype.which(f)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Vector indices of entries that satisfy a given condition.

If `f` is omitted, `which` returns the vector indices of the truthy entries.

If `f` is a function, it is called once for each entry of the original array. `f` is passed the entry, the vector index of the entry and the original array. If the returned value is truthy, the vector index is included in the returned array.

Notes:

* Entries are visited in vector index order.

* If `f` changes the values of still-to-be-visited entries, `which` will see the new values.

* `x.gt(5).which()` is equivalent to `x.which(a => a > 5)`.

* [[where|Basic#method_where]] is typically more useful than `which` for getting subtables. For example, to get the rows of a matrix `x` that have a truthy value in column `3`, `x.where(0, x.col(3))` will always work whereas `x.row(x.col(3).which())` will only work if `x` does not have row keys.

Returns a new array.

---

<a name="method_vec_ind" href="#method_vec_ind">#</a> **vecInd:** `Array.prototype.vecInd(r = null, c = null, p = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Vector indices that correspond to the given row (`r`), column (`c`) and page (`p`) indices/keys.

Omit `r`, `c` or  `p` (or pass `null` or `undefined`) to use the first row, column or page respectively.

Arguments are broadcast to the length of the longest argument.

Returns a new array.

---

<a name="method_posn" href="#method_posn">#</a> **posn:** `Array.prototype.posn(dim = 0, v)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Indices/keys on dimension `dim` that correspond to the vector indices `v`.

Returns a new array.

---