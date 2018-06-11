Comparison between 'set elements' is based on `===`.

---

### Basic Set Theory

These methods ignore shape, keys and labels and return a new array with no duplicate entries. The entries of the returned array appear in the same order as they do in the original array and the argument (starting with the original array).

---

<a name="method_unique" href="#method_unique">#</a> **unique:** `Array.prototype.unique()`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Remove duplicates.

---

<a name="method_set_classic" href="#method_set_classic">#</a><br>
**inter:** `Array.prototype.inter(b)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**union:** `Array.prototype.union(b)`<br>
**diff:** `Array.prototype.diff(b)`<br>
**symmDiff:** `Array.prototype.symmDiff(b)`<br>

Intersection (`inter`), union (`union`), difference (`diff`) and symmetric difference (`symmDiff`).

---

### Other

---

<a name="method_is_unique" href="#method_is_unique">#</a> **isUnique:** `Array.prototype.isUnique()`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Returns `true` if no two entries are equal to each other, otherwise returns `false`.

---

<a name="method_in" href="#method_in">#</a> **in:** `Array.prototype.in(b)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup>

Returns a new cube with boolean entries and the same shape, keys and labels as the original array. An entry of the returned cube is `true` if the corresponding entry of the original array is equal to any entry of `b`.

---

