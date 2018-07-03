The methods in this section are special:

* They do *not* convert the original array to a cube.

* They can be called as standard functions. Specifically, if `dc` is the function exported by DataCube (see [[toCube|Create-Copy-and-Convert#method_to_cube]]), the methods in this section can be called as properties of `dc`. For example:
  ```js
  dc.cube([2,3],7);   //equivalent to [2,3].cube(7)
  dc.rand([2,3],7);   //equivalent to [2,3].rand(7)
  dc.copy(x);         //equivalent to x.copy()
  ```
  When the function approach is used, a non-array first argument and a 1-entry array first argument are equivalent. For example, `dc.cube(5)` is equivalent to `dc.cube([5])` (see [[Arguments]]).

---

### Create

---

<a name="method_cube" href="#method_cube">#</a> **cube:** `Array.prototype.cube(val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

The entries of the returned cube are set to `val`. If `val` is omitted or `undefined`, the returned cube is sparse.

`val` is broadcast.

---

<a name="method_rand" href="#method_rand">#</a> **rand:** `Array.prototype.rand(mx)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

If `mx` is omitted, each entry of the returned cube is a sample from a uniform distribution: *x &isin; [0,1)*.

If passed, `mx` must be a positive integer. Each entry of the returned cube is a sample from a _discrete_ uniform distribution: *x &isin; {0, 1, ..., mx}*.

---

<a name="method_normal" href="#method_normal">#</a> **normal:** `Array.prototype.normal(mu = 0, sigma = 1)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

Each entry of the returned cube is a sample from a normal distribution with mean `mu` and standard deviation `sigma`.

---

<a name="method_step" href="#method_step">#</a> **step:** `Array.step(jump = 1, unit)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

The entries of the original array are interpreted as: `[start, limit]`.

`step` returns an array with entries ranging from `start` to `limit` in steps of `jump`.

If `unit` is passed, `start` and `limit` are converted to dates and `jump` is in units of `unit`. `unit` must be  `'year'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'` or `'milli'`

If `unit` is not passed, `start` and `limit` must be of the same type and can be numbers, or 1-character strings in `'A'`, `'B'`, ..., `'Z'`, `'a'`, ..., `'y'`, `'z'`.

Notes:

* `limit` can be included in the returned array. For example, `[0,6].step(2)` returns `[0,2,4,6]`; whereas `[0,5].step(2)` returns `[0,2,4]`.

* When `start` and `limit` are numbers, `start`, `limit` and `jump` can be any finite numbers. For example, `[1,-3.5].step(-1.5)` returns `[1,-0.5,-2,-3.5]`.

---

### Copy

---

<a name="method_copy" href="#method_copy">#</a> **copy:** `Array.prototype.copy(ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Shallow copy.

Both entries and keys are shallow copied.

`ret` specifies what to return:

* `'full'`: cube with the same entries, shape, keys and labels as the original array

* `'core'`: cube with the same entries and shape as the original array, but no keys or labels

* `'shell'`: cube with the same shape, keys and labels as the original array, but `undefined` entries

* `'array'`: standard array; only the entries are copied

---

### Convert

---

<a name="method_to_cube" href="#method_to_cube">#</a> **toCube:** `Array.prototype.toCube()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Convert a standard array to a cube (does nothing if already a cube).

Returns the cube.

The `dc` function exported by the DataCube package is equivalent to the `toCube` method. For example, `dc([2,3])` is equivalent to `[2,3].toCube()`. If a non-array is passed to `dc`, it returns a 1-entry cube with the passed value as the entry. 

---

<a name="method_to_array" href="#method_to_array">#</a> **toArray:** `Array.prototype.toArray()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Convert a cube to a standard array (does nothing if already a standard array).

Returns the array.

---
