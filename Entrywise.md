Entrywise methods return a new cube with the same shape, keys and labels as the original array (though see [[operator-like methods|Entrywise#method_op_like]]).

---

<a name="method_ew_no_arg" href="#method_ew_no_arg">#</a> **Methods that take no arguments:**&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Name | Function
|:--|:--|
`neg` | `x => -x`
`sqrt` | `Math.sqrt`
`cbrt` | `Math.cbrt`
`abs` | `Math.abs`
`round` | `Math.round`
`floor` | `Math.floor`
`ceil` | `Math.ceil`
`trunc` | `Math.trunc`
`sign` | `Math.sign`
`exp` | `Math.exp`
`expm1` | `Math.expm1`
`log` | `Math.log`
`log10` | `Math.log10`
`log2` |`Math.log2`
`log1p` |`Math.log1p`
`sin` | `Math.sin`
`cos` | `Math.cos`
`tan` | `Math.tan`
`asin` | `Math.asin`
`acos` | `Math.acos`
`atan` | `Math.atan`
`sinh` | `Math.sinh`
`cosh` | `Math.cosh`
`tanh` | `Math.tanh`
`asinh` | `Math.asinh`
`acosh` | `Math.acosh`
`atanh` | `Math.atanh`
`number` | `x => +x`
`string` | `x => '' + x`
`boolean` | `x => !!x`
`date` | `x => new Date(x)`
`isInteger` | `Number.isInteger`
`isFinite` | `Number.isFinite`
`isNaN` | `Number.isNaN`
`toLowerCase` | `String.prototype.toLowerCase`
`toUpperCase` | `String.prototype.toUpperCase`
`trim`  | `String.prototype.trim`
`not` | `x => !x`
`typeof` | `typeof`

---

<a name="method_op_like" href="#method_op_like">#</a> **Operator-like methods:**&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Name | Operator/Function
|:--|:--|
`add` | `+`
`sub` | `-`
`mul` | `*`
`div` | `/`
`rem` | `%`
`pow` | `Math.pow`
`atan2` | `Math.atan2`
`hypot` | `Math.hypot`
`eq`  | `===`
`neq` | `!==`
`lt` | `<`
`lte` | `<=`
`gt` | `>`
`gte` | `>=`
`lof` | `Math.min`
`gof` | `Math.max`
`toExponential` | `Number.prototype.toExponential`
`toFixed` | `Number.prototype.toFixed`
`toPrecision` | `Number.prototype.toPrecision`
`charAt` | `String.prototype.charAt`
`repeat` | `String.prototype.repeat`
`search` | `String.prototype.search`
`test` | `RegExp.prototype.test`
`and` | `&&`
`or` | `\|\|` 

The argument is broadcast. However, operator-like methods are special in that the original array is also broadcast &mdash; i.e. the original array can be a singleton when the argument is not. In this case, the returned cube has the same shape, keys and labels as the argument.

Despite the special behavior of broadcasting, the normal cube conversion rules apply. Specifically, the original array is converted to a cube (if it is not one already) and the argument is left unchanged.

Multiple arguments can be passed to operator-like methods as a shorthand way of chaining the same method. For example, `x.add(y,z)` is equivalent to `x.add(y).add(z)`.

---

<a name="method_cond" href="#method_cond">#</a> **cond:** `Array.prototype.cond(a, b)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Apply the conditional operator `?:` entrywise.

If an entry of the original array is truthy, the returned cube contains the corresponding entry of `a`; otherwise, it contains the corresponding entry of `b`.

`a` and `b` are broadcast.

---

<a name="method_method" href="#method_method">#</a> **method:** `Array.prototype.method(name, arg1, arg2, arg3, ...)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Call method `name` of each entry of the original array. `arg1`, `arg2`, `arg3`, ... are passed to the named method.

All arguments are broadcast:

---

<a name="method_prop" href="#method_prop">#</a> **prop:** `Array.prototype.prop(name)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Get the property `name` of each entry.

`name` is broadcast.

---

<a name="method_set_prop" href="#method_set_prop">#</a> **$prop:** `Array.prototype.$prop(name0, val0, name1, val1, ...)` &emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

For each entry, set property `name0` to `val0`, `name1` to `val1`, ...

If a given property does not exist, it is created.

If a value is a function, it is _not_ used as the new value. Instead, the function is passed the 'current entry' of the original array, the current (vector) index and the original array; the returned value is used as the new property value.

All arguments are broadcast.

Returns the modified cube.

Notes:

* Be careful when using `$prop` to set properties to functions. Since functions are automatically evaluated, use e.g. `x.$prop('a', () => f)` to set property `'a'` of each entry of `x` to the function `f`.

* If an error is thrown when `$prop` attempts to set a property (e.g. if an entry is `undefined`), any already-made changes will persist.

---

<a name="method_cmap" href="#method_cmap">#</a> **cmap:** `Array.prototype.cmap(f, asThis)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

'cube-map'. As the native array method [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), but:

* `cmap` returns a cube with the same shape, keys and labels as the original array

* `map` returns a standard array

---