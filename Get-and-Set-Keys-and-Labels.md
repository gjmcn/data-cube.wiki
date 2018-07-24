---

<a name="method_key" href="#method_key">#</a> **key** `Array.prototype.key(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Returns an array containing the keys on dimension `dim`. The keys are in the same order as in the calling array.

Returns `null` if dimension `dim` does not have keys.

---

<a name="method_set_key" href="#method_set_key">#</a> **$key** `Array.prototype.$key(dim = 0, val = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set keys on dimension `dim` to `val`.

To remove the keys on dimension `dim`, pass `null` as `val` (or pass `undefined` or omit `val`).

Returns the modified cube.

---

<a name="method_label" href="#method_label">#</a> **label** `Array.prototype.label(dim = 0)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Get label of dimension `dim`. Returns `null` if dimension `dim` does not have a label.

---

<a name="method_set_label" href="#method_set_label">#</a> **$label** `Array.prototype.$label(dim = 0, val = null)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10003;]</b></sup>

Set label of dimension `dim` to `val`.

To remove the label of dimension `dim`, pass `null` as `val` (or pass `undefined` or omit `val`).

Returns the modified cube.

---

<a name="method_set_strip" href="#method_set_strip">#</a> **$strip** `Array.prototype.$strip()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Remove all keys and labels.

Returns the modified cube.

---