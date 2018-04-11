Set methods ignore the shape, keys and labels of a cube.

Comparison between 'set elements' is based on string equality. I.e. entries are converted to strings before being compared. For example, the following are considered equal:

* `5` and `'5'`

* `NaN` and `NaN`

* any two objects

* any two functions

### Basic Set Methods

These operators return a vector with no duplicate entries, i.e. no entries that are string-equal to each other. The order of entries is preserved: the entries of the returned vector appear in the same order as they do in the arguments (starting with the first argument). Consequently, when there are 'different duplicates' in the arguments (e.g. `5` and `'5'`), only the entry that appears first can appear in the result.

---

<a name="method_unique" href="#method_unique">#</a> **unique:** `Array.unique()` **--- to do ---**

Remove duplicates.

Returns a new cube (a vector).

---

<a name="method_set_classic" href="#method_set_classic">#</a> **--- to do ---**<br>
**inter:** `Array.inter(b)`<br>
**union:** `Array.union(b)`<br>
**diff:** `Array.diff(b)`<br>
**symmDiff:** `Array.symmDiff(b)`<br>

Standard set theory functions: intersection (`inter`), union (`union`), difference (`diff`) and symmetric difference (`symmDiff`).

Returns a new cube (a vector).

---

### Other

---

<a name="method_is_unique" href="#method_is_unique">#</a> **isUnique:** `Array.isUnique()` **--- to do ---**

Returns true if no two entries are string-equal to each other.

---

<a name="method_in" href="#method_in">#</a> **in:** `Array.in(b)` **--- to do ---**

Returns a vector with the same number of entries as the original array. An entry of the returned vector is `true` if the corresponding entry of the original array is string-equal to an entry of `b`.

---

<a name="method_freq" href="#method_freq">#</a> **freq:** `Array.freq(ret = 'matrix')` **--- to do ---**

Count occurrences of each unique value.

If `ret` is `'matrix'`, `freq` returns a 2-column matrix with column keys `'value'` and `'count'`. The entries of the `'value'` column are strings.

If `ret` is `'dict'`, `freq` returns a dictionary: the row keys are the values, the entries are the counts.

The rows of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

---


