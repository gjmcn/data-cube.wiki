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

<a name="method_tile" href="#method_tile">#</a> **tile:** `Array.prototype.tile(dim = 0, n = 2, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Repeat along dimension `dim` `n` times.

`ret` specifies what to return:

* `'full'`: cube with keys and labels inherited from the original array except on dimension `dim` which has no keys or labels

* `'core'`: cube with no keys or labels

Returns a new cube.

---

<a name="method_tile_to" href="#method_tile_to">#</a> **tileTo:** `Array.prototype.tileTo(y, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Repeat original array as required so that the returned cube has the same shape as `y`.

On each dimension, the required number of 'tiles' must be a non-negative integer.

`ret` specifies what to return:

* `'full'`: on dimensions where the original array and `y` are the same length, the returned cube inherits the keys and labels from the original array; the returned cube has no keys or labels on other dimensions

* `'core'`: cube with no keys or labels

Returns a new cube.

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

<a name="method_concatenate" href="#method_concatenate">#</a><br>
**vert:** `Array.prototype.vert(arg0, arg1, arg2, ...)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup><br>
**horiz:** `Array.prototype.horiz(arg0, arg1, arg2, ...)`<br>
**depth:** `Array.prototype.depth(arg0, arg1, arg2, ...)`

Concatenate vertically (`vert`), horizontally (`horiz`) or 'depthwise' (`depth`).

The original array and all of the arguments must have the same shape except on the 'concatenating dimension'. For example, when concatenating matrices with `horiz`, the matrices must have the same number of rows, but need not have the same number of columns.

None of the arguments are broadcast.

Returns a new cube.

Notes:

* It is more efficient to call `vert`, `horiz` or `depth` once with multiple arguments rather than multiple times with a single argument. For example, `a.horiz(b,c,d)` is more efficient than `a.horiz(b).horiz(c).horiz(d)`.

* Use the native array method [concat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat) to ignore the shape, keys and labels of the original array and all arguments.

---

<a name="method_which" href="#method_which">#</a> **which:** `Array.prototype.which(f)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Vector indices of entries that satisfy a given condition.

If `f` is omitted, `which` returns the vector indices of the truthy entries.

If `f` is a function, it is called once for each entry of the original array. `f` is passed the entry, the vector index of the entry and the original array. If the returned value is truthy, the vector index is included in the returned array.

Notes:

* Entries are visited in vector index order.

* If `f` changes the values of still-to-be-visited entries, `which` will see the new values.

* `x.gt(5).which()` is equivalent to `x.which(a => a > 5)`.

Returns a new array.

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

<a name="method_arrange" href="#method_arrange">#</a> **arrange:** `Array.prototype.arrange(how = null, ret = 'value')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Sort entries.

The original array is treated as a vector; keys and labels are ignored.

`how` specifies how entries should be sorted:

*  omitted (or `null` or `undefined`): default unicode-based behavior of native [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) method

* function: a 'comparison function' &mdash; see [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)

* `'asc'`: ascending (comparison function: `(a,b) => a - b`), suitable for numbers and dates

* `'desc'`: descending (comparison function: `(a,b) => b - a`), suitable for numbers and dates

`ret` specifies what the returned array should contain:

* `'value'`: sorted entry values

* `'index'`: original vector indices of entries

* `'rank'`: ranks of entries

Returns a new array (unlike the native `sort` method which mutates the original array).

---

<a name="method_order" href="#method_order">#</a> **order:** `Array.prototype.order(dim = 0, val, how = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Order rows (or columns or pages depending on `dim`) by ordering the corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array.

`how` specifies how `val` is sorted &mdash; see [[arrange|Basic#method_arrange]].

Returns a new cube.

---

<a name="method_order_key" href="#method_order_key">#</a> **orderKey:** `Array.prototype.orderKey(dim = 0, how = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Sort dimension `dim` by its keys.

`how` specifies how the keys should be sorted &mdash; see [[arrange|Basic#method_arrange]].

Returns a new cube.

---

<a name="method_freq" href="#method_freq">#</a> **freq:** `Array.prototype.freq(key = false)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Count occurrences of each unique value.

The original array is treated as a vector; keys and labels are ignored.

Entries are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements.

If `key` is falsy, `freq` returns a 2-column matrix with column keys `'value'` and `'count'`.

If `key` is truthy, `freq` returns a vector with the values as rows keys and the counts as entries.

The order of values in the returned cube matches the order in which they first appear in the original array.

---

<a name="method_bin" href="#method_bin">#</a> **bin:** `Array.prototype.bin(lim, key, fmt)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Count number of entries in each bin.

The original array is treated as a vector; keys and labels are ignored.

`lim` contains the bin limits. `bin` converts the limits to numbers and sorts them. The first bin includes its lower and upper limits; the other bins include their upper limit, but not their lower limit.

If `key` is falsy, `bin` returns a 3-column matrix with column keys `lower`, `upper` and `count`; the lower bin limits are in the first column, the upper bin limits in the second and the counts in the third.

If `key` is truthy, `freq` returns a vector with bin descriptions (strings) as rows keys and counts as entries.

If passed (and if `key` is truthy), the function `fmt` is used to construct custom bin descriptions. For each bin, `fmt` is passed the lower bin limit, upper bin limit and the bin index.

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(dim = 0, val, ret = 'full', f)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Group rows (or columns or pages depending on `dim`) based on the corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array. Entries of `val` are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

`group` returns a new cube: a vector with the unique values of `val` (order preserved) as row keys. Each entry of the vector is a subcube of the original array with rows (or columns or pages) whose corresponding entries of `val` are the same.

`ret` specifies the type of subcube to use for the entries of the returned vector: `'full'`, `'core'` or `'array'` (see [[subcube|Get-and-Set-Subcubes#subcube]]).

If passed, the function `f` is called on each subcube. The function is passed the subcube, the corresponding entry of `val` and the original array. The vector returned by `group` contains the values returned by `f` instead of the subcubes.

Note: `undefined` and `null` cannot be used as keys. If `val` contains `undefined`, the corresponding row key of the returned vector is the string `'_undefined_'`. Similarly, `'_null_'` is used for `null`.

--- 
