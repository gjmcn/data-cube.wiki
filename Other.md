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

<a name="method_to_cube" href="#method_to_cube">#</a> **toCube:** `Array.prototype.toCube()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Convert a standard array to a cube (if it is not one already).

Returns the cube.

The `dc` function exported by the DataCube package is equivalent to the `toCube` method. For example, `dc([2,3])` is equivalent to `[2,3].toCube()`. If a non-array is passed to `dc`, it returns a 1-entry cube with the passed value as the entry. 

---

<a name="method_vble" href="#method_vble">#</a> **vble:** `Array.prototype.vble(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Each 'observation' in the original array is represented by an object. `dim` indicates which dimension represents the 'variables'. For example, if `dim` is `1`, the columns are the variables and there is an object for each row-page pair. Each object indicates the row and page that it corresponds to and the value of each variable.

Notes:

* Properties representing variables are named using the corresponding indices or keys. If indices are used, property names have the prefix `r_`, `c_` or `p_` depending on the value of `dim`. Keys are converted to strings (unless they are symbols).

* Properties corresponding to dimensions have the dimension labels as names; `'row'`, `'col'` and `'page'` are used where labels do not exist.

* If `dim` is `-1`, each entry of the original array is an observation; the associated object specifies the row, column and page that the entry corresponds to as well as the entry value.

* `vble` does not check for repeated property names. For example, if multiple keys on dimension `dim` convert to the same string, `vble` will set the same property multiple times.

`vble` returns a new array containing the objects in the intuitive order.

---
