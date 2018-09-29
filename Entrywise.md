Entrywise methods typically return a new cube with the same shape, keys and labels as the calling array. The exceptions are [[$prop|Entrywise#method_set_prop]] which returns the calling array and [[operator-like methods|Entrywise#method_op_like]] which can broadcast the calling array.

---

<a name="method_ew_no_arg" href="#method_ew_no_arg">#</a> **Methods that take no arguments:**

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

<a name="method_op_like" href="#method_op_like">#</a> **Operator-like methods; take one argument:**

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

The argument is broadcast. However, operator-like methods are special in that the calling array is also broadcast &mdash; i.e. the calling array can be a singleton when the argument is not. In this case, the returned cube has the same shape, keys and labels as the argument.

Despite the special behavior of broadcasting, the normal cube conversion rules apply. Specifically, the calling array is converted to a cube (if it is not one already) and the argument is left unchanged.

Multiple arguments can be passed to operator-like methods as a shorthand way of chaining the same method. For example, `x.add(y,z)` is equivalent to `x.add(y).add(z)`.

Note: unlike direct application of `&&` or `||`, `and` and `or` do not use short-circuit evaluation.

---

<a name="method_cond" href="#method_cond">#</a> **cond:** `Array.prototype.cond(a, b)`

Apply the conditional operator `?:` entrywise.

If an entry of the calling array is truthy, the returned cube contains the corresponding entry of `a`; otherwise, it contains the corresponding entry of `b`.

`a` and `b` are broadcast.

Note: unlike direct application of `?:`, `cond` does not use short-circuit evaluation.

---

<a name="method_method" href="#method_method">#</a> **method:** `Array.prototype.method(name, arg1, arg2, arg3, ...)`

Call method `name` of each entry of the calling array. `arg1`, `arg2`, `arg3`, ... are passed to the method.

All arguments except `name` are broadcast.

---

<a name="method_call" href="#method_call">#</a> **call:** `Array.prototype.call(f, arg1, arg2, arg3, ...)`

Apply function `f` to each entry of the calling array. `arg1`, `arg2`, `arg3`, ... are passed as additional arguments.

All arguments except `f` are broadcast.

---

<a name="method_cmap" href="#method_cmap">#</a> **cmap:** `Array.prototype.cmap(f, asThis)`

'cube-map'. As the native array method [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), but:

* `cmap` returns a cube with the same shape, keys and labels as the calling array

* `map` returns a standard array

---

<a name="method_prop" href="#method_prop">#</a> **prop:** `Array.prototype.prop(name)`

Get property `name` of each entry.

---

<a name="method_set_prop" href="#method_set_prop">#</a> **$prop:** `Array.prototype.$prop(name, val)` 

For each entry, set property `name` to `val`.

If property `name` does not exist, it is created.

If `val` is a (singleton) function, it is _not_ used as the new value. Instead, the function is passed the 'current entry' of the calling array, its vector index and the calling array; the returned value is used as the new property value.

`val` is broadcast.

Returns the modified cube.

Note: if an error is thrown when `$prop` attempts to set a property (e.g. if an entry is `undefined`), any already-made changes will persist.

---