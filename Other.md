---

<a name="method_unwrap" href="#method_unwrap">#</a> **unwrap:** `Array.prototype.unwrap(dim = 0)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Unwrap dimension `dim` (see [[wrap|Fold-and-Cumulative#method_wrap]]).

Dimension `dim` of the original array must be of length 1. Furthermore, all entries must be arrays/cubes of the same shape with dimensions other than `dim` of length 1.

On dimension `dim`, the returned cube has the same keys and label as the first entry of the original array. On other dimensions, the returned array has the same keys and labels as the original array.

Returns a new cube.

---

<a name="method_compare" href="#method_compare">#</a> **compare:** `Array.prototype.compare(b, assert = true)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Test if the original array is 'the same as' `b`, i.e. has the same shape, keys, labels and entries (`===`).

A cube *can* be the same as a standard array. Specifically, a vector with no keys or labels is the same as a standard array with matching length and entries. Note that `compare` (like almost all cube methods) converts the original array to a cube.

If `assert` is truthy, `compare` returns the original array if it is the same as `b` and throws an error if it is not the same (the error message indicates the difference).

If `assert` is falsy, `compare` returns the original array (which is always truthy) if it is the same as `b` and returns `false` if it is not the same.

---

<a name="method_vble" href="#method_vble">#</a> **vble:** `Array.prototype.vble(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Represent each 'observation' in the original array by an object. `dim` indicates which dimension represents the 'variables'. For example, if `dim` is `1`, the columns are the variables and there is an object for each row-page pair. Each object indicates the row and page that it corresponds to and the value of each variable.

Notes:

* Properties representing variables are named using the corresponding indices or keys. Keys are converted to strings (unless they are symbols).

* Properties corresponding to dimensions have the dimension labels as names; `'row'`, `'col'` and `'page'` are used where labels do not exist.

* If `dim` is `-1`, each entry of the original array is an observation; the associated object specifies the row, column and page that the entry corresponds to as well as the entry value.

* `vble` does not check for repeated property names. For example, if multiple keys on dimension `dim` convert to the same string, `vble` will set the same property multiple times.

`vble` returns a new array containing the objects in the intuitive order.

---

<a name="method_freq" href="#method_freq">#</a> **freq:** `Array.prototype.freq(ret = 'matrix')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Count occurrences of each unique value &mdash; the shape, keys and labels of the original array are ignored.

Entries are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements.

`ret` specifies what to return:

* `'vector'`: vector with the unique values as row keys and the counts as entries

* `'matrix'`: 2-column matrix with column keys `'value'` and `'count'`

The order of the unique values in the returned cube is the same as the order in which the values first appear in the original array.

---

<a name="method_bin" href="#method_bin">#</a> **bin:** `Array.prototype.bin(lim, how = null, ret = 'upper')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Assign each entry to a bin &mdash; the shape, keys and labels of the original array are ignored.

`lim` contains the bin limits which should already be in ascending order (`bin` does _not_ sort them). The first bin includes its lower and upper limits; the other bins include their upper limit, but not their lower limit.

If `how` is omitted (or `null` or `undefined`), `<=` is used to assign entries to bins. If passed, `how` should be a 'comparison function' (see [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)); this is used to compare entries to bin limits.

`bin` returns a new array where each entry of the original array is replaced by its bin. `ret` specifies how each bin is described:

* `'lower'`: lower bin limit

* `'upper'`: upper bin limit

* `'index'`: bin index

* function: the function is passed the lower bin limit, upper bin limit and the bin index; the returned value is used as the bin description.

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(dim = 0, val, ret = 'full', f)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Group rows (or columns or pages depending on `dim`) based on the corresponding entries of `val`.

`val` must have the same number of entries as the length of dimension `dim` on the original array. Entries of `val` are compared using the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

`group` returns a new cube: a vector with the unique values of `val` (order preserved) as row keys. Each entry of the vector is a subcube of the original array with rows (or columns or pages) whose corresponding entries of `val` are the same.

`ret` specifies the type of subcube to use for the entries of the returned vector: `'full'`, `'core'` or `'array'` (see [[subcube|Get-and-Set-Subcubes#subcube]]).

If passed, the function `f` is called on each subcube. The function is passed the subcube, the corresponding entry of `val` and the original array. The vector returned by `group` contains the values returned by `f` instead of the subcubes.

Note: `undefined` and `null` cannot be used as keys. If `val` contains `undefined`, the corresponding row key of the returned vector is the string `'_undefined_'`. Similarly, `'_null_'` is used for `null`.

--- 
