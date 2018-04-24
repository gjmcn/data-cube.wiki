Comparison between 'set elements' is based on `===`.

---

### Basic Set Methods

These methods ignore shape, keys and labels and return a new array with no duplicate entries. The entries of the returned array appear in the same order as they do in the original array and the argument (starting with the original array).

---

<a name="method_unique" href="#method_unique">#</a> **unique:** `Array.prototype.unique()` **--- to do ---**

Remove duplicates.

---

<a name="method_set_classic" href="#method_set_classic">#</a> **--- to do ---**<br>
**inter:** `Array.prototype.inter(b)`<br>
**union:** `Array.prototype.union(b)`<br>
**diff:** `Array.prototype.diff(b)`<br>
**symmDiff:** `Array.prototype.symmDiff(b)`<br>

Standard set theory: intersection (`inter`), union (`union`), difference (`diff`) and symmetric difference (`symmDiff`).

If `b` is not an array, it is treated as a 1-entry array.

---

### Other

---

<a name="method_is_unique" href="#method_is_unique">#</a> **isUnique:** `Array.prototype.isUnique()` **--- to do ---**

Returns `true` if no two entries are equal to each other, otherwise returns `false`.

---

<a name="method_in" href="#method_in">#</a> **in:** `Array.prototype.in(b)` **--- to do ---**

Returns a new cube with boolean entries and the same shape, keys and labels as the original array. An entry of the returned cube is `true` if the corresponding entry of the original array is equal to any entry of `b`.

If `b` is not an array, it is treated as a 1-entry array.

---

