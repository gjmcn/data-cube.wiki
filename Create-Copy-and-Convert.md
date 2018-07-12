The methods in this section are special:

* They do *not* convert the original array to a cube (except for [[toCube|Create-Copy-and-Convert#method_to_cube]]).

* They can be called as standard functions. Specifically, the `dc` function exported by Data-Cube is equivalent to the [[toCube|Create-Copy-and-Convert#method_to_cube]] method; other methods in this section can be called as properties of `dc`. For example:
  ```js
  dc([2,3]);           //equivalent to [2,3].toCube()
  dc.cube([2,3], 7);   //equivalent to [2,3].cube(7)
  dc.rand([2,3], 7);   //equivalent to [2,3].rand(7)
  dc.copy(x);          //equivalent to x.copy()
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

<a name="method_seq" href="#method_seq">#</a> **seq:** `Array.prototype.seq(step = 1, unit)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

The original array is interpreted as `[start, limit]`. The `seq` method returns a new array with entries ranging from `start` to `limit` in steps of `step`. 

If `unit` is omitted (or `undefined`), `start` and `limit` must be of the same type and can be numbers or 1-character strings in `'A'`, `'B'`, ..., `'Y'`, `'Z'`, `'a'`, `'b'`, ..., `'y'`, `'z'`.

If `unit` is passed, the returned array contains dates.  In this case, `start` and `limit` must be dates (or strings/numbers that convert to valid dates) and `unit` must be `'year'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'` or `'milli'`. `step` is in units of `unit`.

Examples:

```js
[0,2].seq();         //-> [0, 1, 2]
[0,6].seq(2);        //-> [0, 2, 4, 6]
[0,5].seq(2);        //-> [0, 2, 4]
[1,-3.5].seq(-1.5);  //-> [1, -0.5, -2, -3.5]
```

Note: when computing a numeric sequence, `limit + 1e-15` is used (or `limit - 1e-15` if `start > limit`) to avoid floating point issues. 

---

<a name="method_lin" href="#method_lin">#</a> **lin:** `Array.prototype.lin(n = 10, ret = 'point')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

The original array is interpreted as `[start, end]`. The `lin` method creates an array of `n` &ge; 2 linearly spaced points from `start` to `end` inclusive.

`ret` specifies what to return:

* `'point'`: the array of linearly spaced points

* `'step'`: a 2-entry array; the first entry is the array of linearly spaced points, the second entry is the step (the distance between points, but negative when `start > end`)

Unlike [[seq|Create-Copy-and-Convert#method_step]], `lin` always computes a numeric sequence. `start` and `end` are automatically converted to numbers so a date sequence can be created using e.g. `[date1,date2].lin().date()`.

Examples:

```js
[0,2].lin(3);      //-> [0, 1, 2]
[1.5,2.4].lin(4);  //-> [1.5, 1.8, 2.1, 2.4]
[2,-4].lin(4);     //-> [2, 0, -2, -4]
```

---

<a name="method_grid" href="#method_grid">#</a> **grid:** `Array.prototype.grid(y, ret = 'value')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

All pairs from the original array and `y`.

Each row of the returned cube represents a 'pair'; the number of columns and what they contain depends on `ret`:

* `'index'`: 2 columns; vector indices of original array, vector indices of `y`

* `'value'`: 2 columns; entries of original array, entries of `y`

* `'both'`: 4 columns; vector indices of original array, entries of original array, vector indices of `y`, entries of `y`

The order of the pairs is intuitive: `grid` iterates over the original array for the first index/entry of `y`, then over the original array for the second index/entry of `y` ...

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
