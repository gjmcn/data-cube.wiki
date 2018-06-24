Notes on set theory methods:

* Set theory methods use the same algorithm as JavaScript's native [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) when comparing 'set elements'. The algorithm is identical to that used for `===` except that `NaN` elements are considered equal (whereas `NaN === NaN` is `false`).

* Passing `undefined` (or `[undefined]`) as an argument is *not* the same as omitting the argument &mdash;  `undefined` is a 1-element 'set'.

---

### Basic Set Theory

These methods ignore shape, keys and labels and return a new array with no duplicate entries. The entries of the returned array appear in the same order as they do in the original array and the arguments (starting with the original array, then the first argument, ...).

---

<a name="method_unique" href="#method_unique">#</a> **unique:** `Array.prototype.unique()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Remove duplicates.

---

<a name="method_basic_set_theory" href="#method_basic_set_theory">#</a><br>
**union:** `Array.prototype.union(arg0, arg1, arg2, ...)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup><br>
**inter:** `Array.prototype.inter(arg0, arg1, arg2, ...)`<br>
**diff:** `Array.prototype.diff(arg0, arg1, arg2, ...)`<br>

`union`: entries that appear in the original array _or any_ of the arguments.

`inter` (intersection): entries that appear in the original array _and all_ of the arguments.

`diff`  (difference): entries that appear in the original array _and none_ of the arguments.

---

### Other

---

<a name="method_is_unique" href="#method_is_unique">#</a> **isUnique:** `Array.prototype.isUnique()`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Returns `true` if no two entries are equal to each other, otherwise returns `false`.

---

<a name="method_is_in" href="#method_is_in">#</a> **isIn:** `Array.prototype.isIn(arg0, arg1, arg2, ...)`&emsp;<sup><b>[added &#10003;&emsp;tests &#10799;]</b></sup>

Returns a new cube with boolean entries and the same shape, keys and labels as the original array. An entry of the returned cube is `true` if the corresponding entry of the original array appears _in any_ of the arguments.

---

