---

### Shape

---

<a name="method_shape" href="#method_shape">#</a> **shape** `Array.prototype.shape()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns a 3-entry array: the number of rows, columns and pages.

---

<a name="method_set_shape" href="#method_set_shape">#</a> **$shape** `Array.prototype.$shape(shp)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set the shape (see `shape`). The number of entries must not change.

`shp` can be:

* omitted (or `undefined`): the number of rows is set to the number of entries; the number of columns and number of pages are set to `1`

* a singleton: the number of rows is set to the value of `shp`; the number of pages is set to `1`; the number of columns is set automatically (to ensure that the number of entries does not change)

* 2-entry array: the number of rows and columns are set to the entries of `shp`; the number of pages is set automatically

* 3-entry array: the number of rows, columns and pages are set to the entries of `shp` 

`$shape` removes all keys and labels and returns the modified cube.

---

<a name="method_n" href="#method_n">#</a> **n:** `Array.prototype.n(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Length of dimension `dim`.

Returns a non-negative integer.

(Note: use the `length` property as normal to get the total number of entries.)

---

### Keys and Labels

---

<a name="method_key" href="#method_key">#</a> **key** `Array.prototype.key(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns an array containing the keys on dimension `dim`. The keys are in the same order as in the original array.

Returns `null` if dimension `dim` does not have keys.

---

<a name="method_set_key" href="#method_set_key">#</a> **$key** `Array.prototype.$key(dim = 0, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set keys on dimension `dim` to `val`.

To remove the keys on dimension `dim`, pass `null` as `val`.

Returns the modified cube.

---

<a name="method_label" href="#method_label">#</a> **label** `Array.prototype.label(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Get label of dimension `dim`. Returns `null` if dimension `dim` does not have a label.

---

<a name="method_set_label" href="#method_set_label">#</a> **$label** `Array.prototype.$label(dim = 0, val)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set label of dimension `dim` to `val`.

To remove the label of dimension `dim`, pass `null` as `val`.

Returns the modified cube.

---

### Other Setters

The following methods are not typical setters: they do not have a corresponding getter and they are not passed any arguments. However, their names include the `$` prefix since they mutate the original array.

---

<a name="method_set_squeeze" href="#method_set_squeeze">#</a> **$squeeze:** `Array.prototype.$squeeze()`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Move dimensions of length greater than 1 'to the front'.

Dimensions that are moved take their keys and labels with them (unlike `$shape` which removes keys and labels).

`$squeeze` changes the original array so is classed as a setter.

Returns the modified cube.

---

<a name="method_set_strip" href="#method_set_strip">#</a> **$strip** `Array.prototype.$strip()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Remove all keys and labels.

Note the `$` in the method name &mdash; `$strip` changes the original array so is classed as a setter.

Returns the modified cube.

---