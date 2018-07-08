The first argument of these methods indicates the dimension to act along. If the dimension argument is `-1`, the shape, keys and labels of the original array are ignored.

---

### Fold

Fold methods act along a given dimension, reducing it to length 1.

---

<a name="method_fold" href="#method_fold">#</a> **fold:** `Array.prototype.fold(dim = 0, f, init)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Fold along dimension `dim` using function `f` and initial 'accumulated value' `init`.

`f` is passed the accumulated value, the 'current entry', the 'current index' (even if dimension `dim` has keys) and the original array. 

`init` must be a singleton so wrap it in an additional array if necessary, e.g. `[[5,6]]`.

If `init` is omitted, the first entry is used and each fold has one less step.

Returns a new cube.

Notes:

* `fold` uses the original shape of the original array to access its entries and to construct the returned cube &mdash; if `f` changes the shape of the original array, the result of `fold` is not affected.

* The relevant keys and labels of the original array are copied to the returned cube before `f` is used.

* If `f` changes the values of still-to-be-visited entries of the original array, `fold` *will* see the new values.

* When `init` is an object (rather than a primitive value such as a number or a string), the same object is used for each fold &mdash; i.e. `init` is *not* copied.  Avoid (or be very careful when) using an `f` that mutates `init`.

* Unlike the native array method [reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce), `fold` does not skip 'holes'. This is significant since DataCube uses sparse arrays (i.e. holes) for uninitialized cubes (e.g. `x = [5].cube()`).

---

<a name="method_fold_one" href="#method_fold_one">#</a> **Convenience fold methods**&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Name | Description | Initial value
|:--|:--|--:|
`sum` | sum | `0`
`prod` | product | `1`
`all` | all truthy? | `true`
`any` | any truthy? | `false`
`count` | count truthy | `0`
`min` | minimum | `Infinity`
`max` | maximum | `-Infinity`
`minPosn` | index/key of minimum | `null`
`maxPosn` | index/key of maximum | `null`
`mean` | mean | `NaN`
`geoMean` | geometric mean | `NaN`
`range` | range | `-Infinity`
`sameType` | same type? | `null`

These methods take the dimension to fold as an argument (default `0`) and return a new cube.

Notes:

* Do not use `sum` with strings. Use `sew` or the native array method [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) with strings.

* `sameType` uses `typeof`. If entries have the same type, the result is a string indicating the type (e.g. `'number'`). Otherwise, the result is `false`.

---

<a name="method_sew" href="#method_sew">#</a> **sew:** `Array.prototype.sew(dim = 0, sep = ',')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Like the native array method [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join), but works along a given dimension.

Returns a new cube.

---

<a name="method_var" href="#method_var">#</a><br>
**var:** `Array.prototype.var(dim = 0, delta = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup><br>
**sd:** `Array.prototype.sd(dim = 0, delta = 0)`<br>

Variance (`var`) and standard deviation (`sd`).

The denominator in the variance calculation for an array/cube `x` is: `x.n(dim) - delta` (or `x.length - delta` if `dim` is `-1`).

Returns a new cube.

---

<a name="method_wrap" href="#method_wrap">#</a> **wrap:** `Array.prototype.wrap(dim = 0, sc = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Each entry of the returned cube is a subcube of the original array. For example, the entries of `x.wrap(1)` are 'row vectors'.

`sc` specifies whether each subcube should be a `'full'` subcube, `'core'` subcube or `'array'` (see the `ret` argument of [[subcube|Get-and-Set-Subcubes#method_subcube]] for details).

Returns a new cube.

---

### Cumulative

Cumulative methods are like fold methods, but include all intermediate results &mdash; so the given dimension is *not* reduced to length 1.

---

<a name="method_cumu" href="#method_cumu">#</a> **cumu:** `Array.prototype.cumu(dim = 0, f, init)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

As [fold](#method_fold), but the returned cube includes all intermediate results.

Returns a new cube with the same shape, keys and labels as the original array (unless `dim` is `-1`).

---

<a name="method_cumu_one" href="#method_cumu_one">#</a> **Convenience cumulative methods**&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Name | Description
|:--|:--|
`cumuSum` | cumulative sum
`cumuProd` | cumulative product
`cumuAll` | cumulative all truthy?
`cumuAny` | cumulative any truthy?
`cumuCount` | cumulative count truthy
`cumuMin` | cumulative min
`cumuMax` | cumulative max
`cumuMinPosn` | cumulative index/key of minimum
`cumuMaxPosn` | cumulative index/key of maximum

These methods take the dimension to work along as an argument (default `0`) and return a new cube.

---

### Other

Methods related to folding and cumulative methods.

Note: these methods can also be passed the dimension `-1` to ignore the shape, keys and labels of the original array. 

---

<a name="method_quantile" href="#method_quantile">#</a> **quantile:** `Array.prototype.quantile(dim = 0, prob = [0, 0.25, 0.5, 0.75, 1], prep = true)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Quantiles corresponding to the probabilities `prob`.

If `prep` is truthy (default), values are converted to numbers and sorted in ascending order (along dimension `dim`) before the quantiles are computed. If the values are already numbers in ascending order, pass a falsy value as `prep`.

`quantile` does not check that entries of the original array are finite.  HERE!!!!!!!!!!!!!!

Returns a new cube.