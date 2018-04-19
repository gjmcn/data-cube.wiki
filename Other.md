---

<a name="method_unwrap" href="#method_unwrap">#</a> **unwrap:** `Array.prototype.unwrap(dim = 0)` **--- to do ---**

Unwrap dimension `dim` (see [[wrap|Reduce-and-Cumulative#method_wrap]]).

Dimension `dim` of the original array must be of length 1. Furthermore, all entries must be arrays/cubes of the same shape with dimensions other than `dim` of length 1.

On dimension `dim`, the returned cube has the same keys and label as the first entry of the original array. On other dimensions, the returned array has the same keys and labels as the original array.

Returns a new cube.

---

<a name="method_compare" href="#method_compare">#</a> **compare:** `Array.prototype.compare(b, behav = 'assert')` **--- to do ---**

Test if the original array is 'the same as' `b`, i.e. has the same shape, keys, labels and entries (`===`).

A cube *can* be the same as a standard array. Specifically, a vector with no keys or labels is the same as a standard array with matching length and entries. Note that `compare` (like all cube methods) converts the original array to a cube.

If `behav` is `'assert'`, `compare` returns the original array if it is the same as `b` and throws an error if it is not the same (the error message indicates the difference).

If `behav` is `'test'`, `compare` returns the original array (which is always truthy) if it is the same as `b` and returns `false` if it is not the same.

---