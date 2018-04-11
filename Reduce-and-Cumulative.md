
The first argument of these methods (`dim`) indicates the dimension to act along. If `dim` is `-1`, the original array is treated as a vector with no keys or labels.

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
`range` | range
`wrap` | wrap in a cube, e.g. the entries of `x.wrap(1)` are 'row vectors'
`same` | type (uses `typeof`); `false` if not all same type; `undefined` if dimension has zero length

These methods take the dimension to reduce as an argument (default `0`) and return a new cube.

---

<a name="method_var" href="#method_var">#</a> **var:** `Array.var(dim = 0, n)` **--- to do ---**

Variance. If `n` is truthy, the number of observations (the length of the relevant dimension) is used for normalization. Otherwise, one less than the number of observations is used.

Returns a new cube.

---

<a name="method_sd" href="#method_sd">#</a> **sd:** `Array.sd(dim = 0, n)` **--- to do ---**

Standard deviation. `x.sd()` is equivalent to `x.var().sqrt()`.

Returns a new cube.

---

<a name="method_fuse" href="#method_fuse">#</a> **fuse:** `Array.fuse(dim = 0, sep = ',')` **--- to do ---**

Like the native array method `join`, but works along a given dimension.

Returns a new cube.

---

<a name="method_min_max" href="#method_min_max">#</a>**--- to do ---**<br>
**min:** `Array.min(dim = 0, ret = 'value')`<br>
**max:** `Array.max(dim = 0, ret = 'value')`<br>

Minimum/Maximum.

`ret` specifies what should be returned:

* `'value'`: the minimum/maximum value

* `'index'`: the index of the minimum/maximum value

* `'key'`: the key of the minimum/maximum value

These methods return a new cube.

---

<a name="method_first_last" href="#method_first_last">#</a>**--- to do ---**<br>
**first:** `Array.first(dim = 0, cb, ret = 'value')`<br>
**last:** `Array.last(dim = 0, cb, ret = 'value')`<br>

If `cb` is omitted, finds the first/last truthy entry.

If passed, `cb` should be a function. `first`/`last` finds the first/last entry where `cb` returns a truthy value when applied to the entry. `cb` is passed the index of the entry on dimension `dim` and the original array as the second and third argument respectively.

`ret` specifies what should be returned:

* `'value'`: the value of the found entry

* `'index'`: the index of the found entry

* `'key'`: the key of the found entry

These methods return a new cube.

---

### Pseudo-Reduce

These methods do not typically reduce the length of the relevant dimension to 1.

---

<a name="method_quantile" href="#method_quantile">#</a> **quantile:** `Array.quantile(dim = 0, prob = [0, 0.25, 0.5, 0.75, 1])` **--- to do ---**

Quantiles corresponding to the probabilities `prob`.

`quantile` throws an error if any values are (or convert to) `NaN`.

Returns a new cube.

---

<a name="method_summary" href="#method_summary">#</a> **summary:** `Array.summary(dim = 0)` **--- to do ---**

Summarize entries: type and (if all entries are finite numbers) summary statistics. [`same`](#method_reduce_one) is used to get type.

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

These methods take the dimension to work along as an argument (default `0`) and return a new cube with the same shape as the original array.

---
