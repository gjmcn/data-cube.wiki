---

<a name="method_arrange" href="#method_arrange">#</a> **arrange:** `Array.prototype.arrange(how = null, ret = 'value')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Sort entries &mdash; the shape, keys and labels of the original array are ignored.

`how` specifies how entries should be sorted:

*  omitted (or `null` or `undefined`): default unicode-based behavior of native [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) method

* function: a 'comparison function' &mdash; see [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)

* `'asc'`: ascending (comparison function: `(a,b) => a - b`), suitable for numbers and dates

* `'desc'`: descending (comparison function: `(a,b) => b - a`), suitable for numbers and dates

`ret` specifies what the returned array should contain:

* `'value'`: sorted entries

* `'index'`: original vector indices of sorted entries

* `'rank'`: ranks of entries

Returns a new array (unlike the native `sort` method which mutates the original array).

---

<a name="method_order" href="#method_order">#</a> **order:** `Array.prototype.order(dim = 0, val, how = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Order rows (or columns or pages depending on `dim`) by ordering the corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array.

`how` specifies how `val` is sorted &mdash; see [[arrange|Sort#method_arrange]].

Returns a new cube.

---

<a name="method_order_key" href="#method_order_key">#</a> **orderKey:** `Array.prototype.orderKey(dim = 0, how = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Sort dimension `dim` by its keys.

`how` specifies how the keys are sorted &mdash; see [[arrange|Sort#method_arrange]].

Returns a new cube.

---

<a name="method_bin" href="#method_bin">#</a> **bin:** `Array.prototype.bin(lim, how = null, ret = 'upper')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Assign each entry to a bin &mdash; the shape, keys and labels of the original array are ignored.

`lim` contains the bin limits.

`how` specifies how the bin limits are sorted and how entries are compared to bin limits &mdash; see [[arrange|Sort#method_arrange]].

`ret` specifies how each bin is described in the returned array:

* `'lower'`: lower bin limit

* `'upper'`: upper bin limit

* `'index'`: bin index

* function: the function is passed the lower bin limit, upper bin limit and the bin index; the returned value is used as the bin description

`bin` returns a new array where each entry of the original array is replaced by its bin description. 

---