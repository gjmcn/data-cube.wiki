---

<a name="method_concatenate" href="#method_concatenate">#</a><br>
**vert:** `Array.prototype.vert(arg0, arg1, arg2, ...)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup><br>
**horiz:** `Array.prototype.horiz(arg0, arg1, arg2, ...)`<br>
**depth:** `Array.prototype.depth(arg0, arg1, arg2, ...)`

Concatenate vertically (`vert`), horizontally (`horiz`) or 'depthwise' (`depth`).

The original array and all of the arguments must have the same shape except on the 'concatenating dimension'. For example, when concatenating matrices with `horiz`, the matrices must have the same number of rows, but need not have the same number of columns.

None of the arguments are broadcast.

Returns a new cube.

Notes:

* It is more efficient to call `vert`, `horiz` or `depth` once with multiple arguments rather than multiple times with a single argument. For example, `a.horiz(b,c,d)` is more efficient than `a.horiz(b).horiz(c).horiz(d)`.

* Use the native array method [concat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat) to ignore the shape, keys and labels of the original array and all arguments.

---

<a name="method_tile" href="#method_tile">#</a> **tile:** `Array.prototype.tile(dim = 0, n = 2, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Repeat along dimension `dim` `n` times.

`ret` specifies what to return:

* `'full'`: cube with keys and labels inherited from the original array except on dimension `dim` which has no keys or labels

* `'core'`: cube with no keys or labels

Returns a new cube.

---

<a name="method_tile_to" href="#method_tile_to">#</a> **tileTo:** `Array.prototype.tileTo(y, ret = 'full')`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Repeat original array as required so that the returned cube has the same shape as `y`.

On each dimension, the required number of 'tiles' must be a non-negative integer.

`ret` specifies what to return:

* `'full'`: on dimensions where the original array and `y` are the same length, the returned cube inherits the keys and labels from the original array; the returned cube has no keys or labels on other dimensions

* `'core'`: cube with no keys or labels

Returns a new cube.

---