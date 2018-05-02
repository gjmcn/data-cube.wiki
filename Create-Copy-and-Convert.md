---

### Create

These are the only cube methods that do not convert the original array to a cube.

---

<a name="method_cube" href="#method_cube">#</a> **cube:** `Array.prototype.cube(val)` **--- to do ---**

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

The entries of the returned cube are set to `val`.

`val` is broadcast.

---

<a name="method_rand" href="#method_rand">#</a> **rand:** `Array.prototype.rand(mx)` **--- to do ---**

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

If `mx` is omitted, each entry of the returned cube is a sample from a uniform distribution: *x &isin; [0,1)*.

If passed, `mx` must be a positive integer. Each entry of the returned cube is a sample from a _discrete_ uniform distribution: *x &isin; {0, 1, ..., mx}*.

---

<a name="method_normal" href="#method_normal">#</a> **normal:** `Array.prototype.normal(mu = 0, sigma = 1)` **--- to do ---**

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

Each entry of the returned cube is a sample from a normal distribution with mean `mu` and standard deviation `sigma`.

---

<a name="method_categ" href="#method_categ">#</a> **categ:** `Array.prototype.categ(prob, ret = 'index')` **--- to do ---**

Returns a new cube with shape specified by the original array: `[nRows, nColumns, nPages]`. If a dimension length is omitted or `undefined`, it defaults to 1.

Each entry of the returned cube is a sample from the categorical distribution `prob`. The entries of `prob` must be non-negative and finite, but need not sum to 1 since `categ` will normalize them.

`ret` specifies what each entry of the returned cube should contain:

* `index`: vector index of the corresponding entry of `prob`

* `key`: row key of the corresponding entry of `prob` &mdash; `prob` must be a dictionary when this option is used

---

<a name="method_step" href="#method_step">#</a> **step:** `Array.step()` **--- to do ---**

The entries of the original array are interpreted as: `[start, finish, jump, unit, utc]`.

`step` returns an array with entries ranging from `start` to `finish` in steps of `jump`.

Notes:

* `start` and `finish` must be of the same type and can be numbers, dates or 1-character strings from `'A'`, `'B'`, ..., `'Z'`, `'a'`, ..., `'y'`, `'z'`.

* `jump` is `1` by default &mdash; i.e. if omitted or `undefined`.

* `unit` (default: `'day'`)  is only used with dates. Valid values are `'year'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'`, `'milli'`.

* `utc` (default: `false`) is only used with dates. If truthy, UTC time is used; if falsy, local time is used.

---

<a name="method_from_object" href="#method_from_object">#</a> **fromObject:** `Array.fromObject(obj)` **--- to do ---**

Returns a dictionary. The property names of the object `obj` are the row keys, the property values are the entries.

Uses `Object.getOwnPropertyNames(obj)` to get property names.

`fromObject` is called as a method of `Array`, e.g. `Array.fromObject({a:5, b:6})`.

---

<a name="method_from_map" href="#method_from_map">#</a> **fromMap:** `Array.fromMap(mp)` **--- to do ---**

Returns a dictionary. The keys of the map  `mp` are the row keys, the values are the entries.

`fromMap` is called as a method of `Array`, e.g. `Array.fromMap(new Map([['a', 5], ['b', 6]]))`.

---

### Copy

---

<a name="method_copy" href="#method_copy">#</a> **copy:** `Array.prototype.copy(ret = 'cube')` **--- to do ---**

Shallow copy.

Both entries and keys are shallow copied.

`ret` specifies what to return:

* `'cube'`: cube with the same entries, shape, keys and labels as the original array

* `'core'`: cube with the same entries and shape as the original array, but no keys or labels

* `'shell'`: cube with the same shape, keys and labels as the original array, but the entries are not set

* `'array'`: standard array; only the entries are copied

---

### Convert

---

<a name="method_to_cube" href="#method_to_cube">#</a> **toCube:** `Array.prototype.toCube()` **--- to do ---**

Convert a standard array to a cube (if it is not one already).

Returns the cube.

---