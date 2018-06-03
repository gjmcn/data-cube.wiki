---

### Shape

---

<a name="method_shape" href="#method_shape">#</a> **shape** `Array.prototype.shape()`

Returns a 3-entry array: the number of rows, columns and pages.

---

<a name="method_set_shape" href="#method_set_shape">#</a> **$shape** `Array.prototype.$shape(shp)`

Set the shape (see `shape`). The number of entries must not change.

`shp` can be:

* omitted (or `undefined`): the number of rows is set to the number of entries; the number of columns and number of pages are set to `1`

* a singleton: the number of rows is set to the value of `shp`; the number of pages is set to `1`; the number of columns is set automatically (to ensure that the number of entries does not change)

* 2-entry array: the number of rows and columns are set to the entries of `shp`; the number of pages is set automatically

* 3-entry array: the number of rows, columns and pages are set to the entries of `shp` 

`$shape` removes all keys and labels and returns the modified cube.

---

<a name="method_n" href="#method_n">#</a> **n:** `Array.prototype.n(dim = 0)`

Length of dimension `dim`.

Returns a non-negative integer.

(Note: use the `length` property as normal to get the total number of entries.)

---

### Keys and Labels

---

<a name="method_key" href="#method_key">#</a> **key** `Array.prototype.key(dim = 0)`

Returns an array containing the keys on dimension `dim`. The keys are in the same order as in the original array.

Returns `undefined` if dimension `dim` does not have keys.

---

<a name="method_set_key" href="#method_set_key">#</a> **$key** `Array.prototype.$key(dim = 0, val)`

Set keys on dimension `dim` to `val`.

To remove the keys on dimension `dim`, pass `null` as `val`.

Returns the modified cube.

---

<a name="method_label" href="#method_label">#</a> **label** `Array.prototype.label(dim = 0)`

Get label of dimension `dim`. Returns `undefined` if the dimension does not have a label.

---

<a name="method_set_label" href="#method_set_label">#</a> **$label** `Array.prototype.$label(dim = 0, val)`

Set label of dimension `dim` to `val`.

To remove the label of dimension `dim`, pass `null` as `val`.

Returns the modified cube.

---

### Other

---

<a name="method_diag" href="#method_diag">#</a> **diag:** `Array.prototype.diag()` **--- to do ---**

Get main diagonal.

Returns a new cube.

---

<a name="method_set_diag" href="#method_set_diag">#</a> **$diag:** `Array.prototype.$diag(val)` **--- to do ---**

Set main diagonal to `val`.

`val` is broadcast.

Returns the modified cube.

---

<a name="method_set_strip" href="#method_set_strip">#</a> **$strip** `Array.prototype.$strip()` **--- to do ---**

Remove all keys and labels.

Note the `$` in the method name &mdash; `$strip` changes the original array so is classed as a setter.

Returns the modified cube.

---