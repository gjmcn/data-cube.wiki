Entrywise methods return a new cube with the same shape, keys and labels as the original array (though see [[operator-like|Entrywise#method_op_like]] methods).

---

<a name="method_ew_no_arg" href="#method_ew_no_arg">#</a> **Methods that take no arguments:** **--- to do ---**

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

Example:

```js
[4,9].sqrt();   //-> [2,3]
```

---

<a name="method_op_like" href="#method_op_like">#</a> **Operator-like methods, take one argument:** **--- to do ---**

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

Note: despite the special behavior of broadcasting, the normal cube conversion rules apply. Specifically, the original array is converted to a cube (if it is not one already) and the argument is left unchanged.

Example:

```js
[3,4].add(5);       //-> [8,9]
[3].add([4,5]);     //-> [7,8]
[3,4].add([5,6]);   //-> [8,10]
```

---

<a name="method_sew" href="#method_sew">#</a> **sew:** `Array.prototype.sew(arg0, arg1, arg2, ...)` **--- to do ---**

`sew` is a convenience method: `x.sew(arg0, arg1, arg2)` is equivalent to  `x.add(arg0).add(arg1).add(arg2)`.

Example:

```js
['a','b'].sew('c',['d','e'],'f'); //-> ['acdf','bcef'] 
```

---

<a name="method_method" href="#method_method">#</a> **method:** `Array.prototype.method(name, arg1, arg2, arg3, ...)` **--- to do ---**

Call method `name` of each entry of the original array. `arg1`, `arg2`, `arg3`, ... are passed to the named method.

All arguments except `name` are broadcast:

```js
let s = ['abcd','vwxyz'];
s.method('substr', 1, 2);       //-> ['bc','wx']
s.method('substr', [1,2], 3);   //-> ['bcd','xyz']
s.method('substr', 1, [2,3]);   //-> ['bc','wxy']
```

---

<a name="method_prop" href="#method_prop">#</a> **prop:** `Array.prototype.prop(name)` **--- to do ---**

Get the property `name` of each entry.

`name` is broadcast.

Often used with an array-of-objects or an array-of-arrays.

```js
['xy','xyz'].prop('length');                //-> [2,3]
[{a:1, b:2}, {b:3, c:4}].prop(['b','c']);   //-> [2,4]
[[4,5], [6,7,8]].prop(1);                   //-> [5,7]
```

---

<a name="method_set_prop" href="#method_set_prop">#</a> **$prop:** `Array.prototype.$prop(name0, val1, name1, val1, ...)` **--- to do ---**

Set the property `name0` inside each entry to `val0`, and the property `name1` to `val1`, ...

Often used with an array-of-objects or an array-of-arrays.

All arguments are broadcast.

Returns the modified cube.

```js
let x = [{a:1, b:2}, {b:3, c:4}];
x.$prop('b', 5);                      //-> [{a:1, b:5}, {b:5, c:4}]
x.$prop(['a','c'], 6, 'b', [7,8]});   //-> [{a:6, b:7, c:6}, {a:6, b:8, c:6}];

let y = [[4,5], [6,7,8]];
y.$prop(1, [9,10]);           //-> [[4,9], [6,10,8]]
y.$prop(0, 11, 1, [12,13]);   //-> [[11,12], [11,13,8]]
```

---

<a name="method_cap" href="#method_cap">#</a> **cap:** `Array.prototype.cap(f)` **--- to do ---**

'cube-map'. As the native array method [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), but:

* `cap` returns a cube with the same shape, keys and labels as the original array

* `map` returns a standard array

---