The first argument of these methods (`dim`) indicates the dimension to act along. If `dim` is `-1`, the original array is treated as a vector with no keys or labels.

---

### Reduce

Reduce methods act along a given dimension, reducing it to length 1.

---

<a name="method_reduce_one" href="#method_reduce_one">#</a> **Basic reduction methods** **--- to do ---**

Name | Description
|:--|:--|
`sum` | sum
`prod` | product
`all` | all truthy?
`any` | any truthy?
`truthy` | count truthy
`mean` | mean
`geoMean` | geometric mean
`norm` | normalize: divide by total so sum to 1
`range` | range
`same` | type (uses `typeof`); `false` if not all same type; `undefined` if dimension has zero length

These methods take the dimension to reduce as an argument (default `0`) and return a new cube.

Note: Do not use `sum` with strings &mdash; the resulting strings will have an unexpected `'0'` at the beginning. Use `fuse` or the native array method [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) with strings.

---

<a name="method_var" href="#method_var">#</a> **var:** `Array.prototype.var(dim = 0, n)` **--- to do ---**

Variance. If `n` is truthy, the number of observations (the length of the relevant dimension) is used for normalization. Otherwise, one less than the number of observations is used.

Returns a new cube.

---

<a name="method_sd" href="#method_sd">#</a> **sd:** `Array.prototype.sd(dim = 0, n)` **--- to do ---**

Standard deviation. `x.sd()` is equivalent to `x.var().sqrt()`.

Returns a new cube.

---

<a name="method_fuse" href="#method_fuse">#</a> **fuse:** `Array.prototype.fuse(dim = 0, sep = ',')` **--- to do ---**

Like the native array method [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join), but works along a given dimension.

Returns a new cube.

---

<a name="method_min_max" href="#method_min_max">#</a>**--- to do ---**<br>
**min:** `Array.prototype.min(dim = 0, location = false)`<br>
**max:** `Array.prototype.max(dim = 0, location = false)`<br>

Minimum/Maximum.

If `location` is truthy, these methods find the index or key of the minimum/maximum value rather than the value itself.

These methods return a new cube.

---

<a name="method_first_last" href="#method_first_last">#</a>**--- to do ---**<br>
**first:** `Array.prototype.first(dim = 0, cb, location = false)`<br>
**last:** `Array.prototype.last(dim = 0, cb, location = false)`<br>

If `cb` is omitted (or `undefined`), these methods find the first/last truthy value.

If passed, `cb` should be a function. These methods find the first/last value where `cb` returns truthy when applied to the value. `cb` is passed the relevant index/key on dimension `dim` and the original array as the second and third argument respectively.

If `location` is truthy, these methods find the index or key of the first/last truthy value rather than the value itself.

These methods return a new cube.

---

<a name="method_wrap" href="#method_wrap">#</a> **wrap:** `Array.prototype.wrap(dim = 0, f)` **--- to do ---**

If `f` is omitted, each entry of the returned cube is a subcube  of the original array where all dimensions except `dim` (possibly) have length 1. For example, the entries of `x.wrap(1)` are 'row vectors'.

If passed, `f` should be a function. The function is applied to each subcube (see behavior when `f` is omitted) and the returned values are used as the entries of the returned cube.

Notes:

* If `f` changes still-to-be-visited entries of the original array, subsequent applications of `f` will use the new values.

* If `f` changes the shape, keys or labels of the original array, subsequent applications of `f` will not see the changes.

Returns a new cube.

---

### Pseudo-Reduce

These methods do not typically reduce the length of the relevant dimension to 1.

---

<a name="method_quantile" href="#method_quantile">#</a> **quantile:** `Array.prototype.quantile(dim = 0, prob = [0, 0.25, 0.5, 0.75, 1])` **--- to do ---**

Quantiles corresponding to the probabilities `prob`.

`quantile` throws an error if any values of the original array are (or convert to) `NaN`.

Returns a new cube.

---

<a name="method_summary" href="#method_summary">#</a> **summary:** `Array.prototype.summary(dim = 0)` **--- to do ---**

Summarize entries: type and (if all entries are finite numbers) summary statistics. [same](#method_reduce_one) is used to get type.

Returns a new cube.

---

### Cumulative

---

Name | Description
|:--|:--|
`cuSum` | cumulative sum
`cuProd` | cumulative product
`cuMax` | cumulative max
`cuMin` | cumulative min
`cuTruthy` | cumulative count truthy

These methods take the dimension to work along as an argument (default `0`) and return a new cube with the same shape, keys and labels as the original array.

---
