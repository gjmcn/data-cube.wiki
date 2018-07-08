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

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(dim = 0, val, ent = 'subcube')`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Group rows (or columns or pages depending on `dim`) on `val`.

If _n_ is the length of dimension `dim` on the original array, `val` can have:

* _n_ entries: `group` returns a vector with the unique values of `val` (order preserved) as row keys. Each entry of the vector is based on the associated subcube of the original array (see below).

* _2n_ entries: `val` is split into two 'grouping vectors'. `group` returns a matrix with the unique values of the first grouping vector (order preserved) as row keys and the unique values of the second grouping vector (order preserved) as column keys. Each entry of the matrix is based on the associated subcube of the original array (see below).

* _3n_ entries: `val` is split into three grouping vectors and `group` returns a cube with row, column and page keys.

`group` partitions the rows (or columns or pages depending on `dim`) into subcubes. If `val` has _n_ entries, there is one subcube associated with each unique value of `val`. When `val` has _2n_ entries, there is a subcube for each pair of unique values from the two groupin !!!!!!!!!!!!!!!!!

Each entry of the returned cube is associated with a subcube of the original array. For example, if `dim` is `0` and `val` has _n_ entries, the rows of the original array are partitioned into 

the first subcube contains the rows of the original array (order preserved) whose corresponding entries of `val` are the same as the first unique value of `val`. This idea generalises intuitively to other values of `dim` and where `val` has _2n_ or _3n_ entries.

`ent` specifies what each entry of the returned cube contains:

* `'subcube'`: the associated subcube

* `'count'`: the length of dimension `dim` on the subcube

* function: the result of applying the function to the subcube 

Notes:

* Uniqueness and equality is based on the same algorithm that [[set theory methods|Set-Theory]] use to compare set elements. 

* `group` is often used to group the rows of a matrix on one or more columns. For example, `x.group(0, x.col(['class','grade'])`.

* `undefined` and `null` cannot be used as keys. If `val` contains `undefined`, the corresponding row key of the returned vector is the string `'_undefined_'`. Similarly, `'_null_'` is used for `null`.

--- 
