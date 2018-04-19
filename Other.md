---

<a name="method_unwrap" href="#method_unwrap">#</a> **unwrap:** `Array.prototype.unwrap(dim = 0)` **--- to do ---**

Unwrap dimension `dim` (see [[wrap|Reduce-and-Cumulative#method_wrap]]).

Dimension `dim` of the original array must be of length 1. Furthermore, all entries must be arrays/cubes of the same shape with dimensions other than `dim` of length 1.

On dimension `dim`, the returned cube has the same keys and label as the first entry of the original array. On other dimensions, the returned array has the same keys and labels as the original array.

Returns a new cube.

---

<a name="method_assert" href="#method_assert">#</a> **assert:** `Array.prototype.assert(b, throw = true)` **--- to do ---**

Test if the original array is 'the same as' `b`:

* both cubes or both standard arrays

* same shape, keys and labels

* same entries: arrays and cubes are compared recursively using `assert`; everything else is compared with `===` (so for non-array objects, corresponding entries are only 'the same' if they reference the same object)

If `throw` is `true`, `assert` returns the original array if it is the same as `b` and throws an error if it is not the same (the error message indicates the difference).

If `throw` is `false`, `assert` returns the original array if it is the same as `b` and returns `false` if it is not the same. Since the original array will (like all arrays) be truthy, `assert` behaves as an 'is equal' test when `throw` is `false`.

---