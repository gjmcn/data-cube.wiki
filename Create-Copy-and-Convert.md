### Create

---

<a name="method_cube" href="#method_cube">#</a> **cube:** `Array.prototype.cube(val)` **--- to do ---**

Returns a new cube with shape specified by the original array and entries set to `val`.

`val` is broadcast.

---

<a name="method_rand" href="#method_rand">#</a> **rand:** `Array.prototype.rand(mx)` **--- to do ---**

Returns a new cube with shape specified by the original array.

If called with no arguments, each entry of the returned cube is a sample from a uniform distribution: *x &isin; [0,1)*.

If passed, `mx` should be a positive integer. Each entry of the returned cube is a sample from a _discrete_ uniform distribution: *x &isin; {0, 1, ..., mx}*.

---

<a name="method_normal" href="#method_normal">#</a> **normal:** `Array.prototype.normal(mu = 0, sigma = 1)` **--- to do ---**

Returns a new cube with shape specified by the original array.

Each entry of the returned cube is a sample from a normal distribution with mean `mu` and standard deviation `sigma`.

---

<a name="method_categ" href="#method_categ">#</a> **categ:** `Array.prototype.categ(prob, ret = 'index')` **--- to do ---**

Returns a new cube with shape specified by the original array.

Each entry of the returned cube is a sample from the categorical distribution `prob`. The entries of `prob` must be non-negative and finite, but need not sum to 1 since `categ` will normalize them.

`ret` specifies what each entry of the returned cube should contain:

* `index`: vector index of the corresponding entry of `prob`

* `key`: row key of the corresponding entry of `prob` &mdash; `prob` must be a dictionary when this option is used

---

<a name="method_step" href="#method_step">#</a> **step:** `Array.step(start, finish, jump = 1, unit = 'day', utc = false)` **--- to do ---**

Returns a vector with entries ranging from `start` to `finish` in steps of `jump`.

`start` and `finish` must be of the same type and can be numbers, dates or strings (individual letters).

`unit` is only used with dates. Valid values are `'year'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'`, `'milli'`.

`utc` is only used with dates. If truthy, UTC time is used; if falsy, local time is used.

`step` is called as a method of `Array`, e.g. `Array.step(1,10)`.

---

<a name="method_dict" href="#method_dict">#</a> **dict:** `Array.prototype.dict(val)` **--- to do ---**

Returns a vector with entries set to `val` and the entries of the original array as row keys.

`val` is broadcast.

---

<a name="method_from_object" href="#method_from_object">#</a> **fromObject:** `Array.fromObject(obj)` **--- to do ---**

Returns a vector with row keys. The property names of the object `obj` are the row keys, the property values are the entries.

Uses `Object.getOwnPropertyNames(obj)` to get property names.

`fromObject` is called as a method of `Array`, e.g. `Array.fromObject({a:5, b:6})`.

---

### Copy

---

<a name="method_copy" href="#method_copy">#</a> **copy:** `Array.prototype.copy()` **--- to do ---**

Shallow copy. The copy is a cube even if the original array is not.

---

<a name="method_core" href="#method_core">#</a> **core:** `Array.prototype.core()` **--- to do ---**

As `copy`, but the copy does not have keys or labels.

---

<a name="method_shell" href="#method_shell">#</a> **shell:** `Array.prototype.shell(val)` **--- to do ---**

Returns a new cube with the same shape, keys and labels as the original array and entries set to `val`.

`val` is broadcast.

---

### Convert

---

<a name="method_to_cube" href="#method_to_cube">#</a> **toCube:** `Array.prototype.toCube()` **--- to do ---**

Convert a standard array to a cube (if it is not one already).

Returns the cube.

---