---

<a name="method_flip" href="#method_flip">#</a> **flip:** `Array.prototype.flip(dim = 0)`
&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Reverse the order of dimension `dim`.

Returns a new cube.
 
---

<a name="method_roll" href="#method_roll">#</a> **roll:** `Array.prototype.roll(dim = 0, shift = 1)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Circular shift dimension `dim` by `shift`. Use a negative `shift` to shift backwards.

Returns a new cube.

---

<a name="method_shuffle" href="#method_shuffle">#</a> **shuffle:** `Array.prototype.shuffle(dim = 0, n = null)`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Shuffle dimension `dim`.

`n` is the number of rows (or columns or pages depending on `dim`) in the returned cube. Omit `n` (or pass `undefined` or `null`) to get all rows; pass a number to 'sample without replacement'.

Returns a new cube.

---

<a name="method_sample" href="#method_sample">#</a> **sample:** `Array.prototype.sample(dim = 0, n = 1, prob = null)`
&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Sample `n` rows, columns or pages with replacement.

If `prob` is omitted (or `undefined` or `null`), each row (or column or page depending on `dim`) is chosen with equal probability. Otherwise, `prob` specifies the probability of each row. The entries of `prob` must be non-negative and finite, but need not sum to 1 (`sample` will normalize them).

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

<a name="method_order" href="#method_order">#</a> **order:** `Array.prototype.order(how = 'asc', ret = 'value')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Sort entries.

The original array is treated as a vector; keys and labels are ignored.

`how` can be `'asc'` (ascending) or `'desc'` (descending). All entries of the original array must be of the same type:

* string: sorting is based on Unicode character values

* number: `order` throws an error if any entries are `NaN`

* date: `order` throws an error if any entries are invalid dates

* boolean: `true` is greater than `false`

Alternatively, `how` can be a 'comparison function': `order` will behave like the native array method [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) except that `order` returns a new array rather than sorting in place. When a comparison function is used, there are no type restrictions.

`ret` specifies what the returned array should contain:

* `'value'`: sorted entry values

* `'index'`: original indices of entries

* `'rank'`: ranks of entries

Returns a new array.

---

<a name="method_order_key" href="#method_order_key">#</a> **orderKey:** `Array.prototype.orderKey(dim = 0, how = 'asc', convert = 'none')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Sort dimension `dim` by its keys.

As with `order`, `how` can be `'asc'`, `'desc'` or a comparison function.

`convert` specifies what type the keys should be converted to for the purpose of sorting. Valid values are `'string'`,  `'number'`, `'date'` and `'none'` (no conversion).

Returns a new cube.

---

<a name="method_freq" href="#method_freq">#</a> **freq:** `Array.prototype.freq(dict = false)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Count occurrences of each unique value. `===` is used to compare entries.

If `dict` is falsy, `freq` returns a 2-column matrix with column keys `'value'` and `'count'`.

If `dict` is truthy, `freq` returns a dictionary: the row keys are the values, the entries are the counts.

The rows of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

---
