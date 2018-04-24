---

<a name="method_n" href="#method_n">#</a> **n:** `Array.prototype.n(dim = 0)` **--- to do ---**

Length of dimension `dim`.

Returns a non-negative integer.

(Note: use the `length` property as normal to get the total number of entries.)

---

<a name="method_tp" href="#method_tp">#</a> **tp:** `Array.prototype.tp(r = 1, c = 0, p = 2)` **--- to do ---**

Transpose.

The arguments should be a permutation of 0, 1 and 2 that specifies how the dimensions should be rearranged. The default arguments correspond to swapping the rows and columns.

Returns a new cube.

---

<a name="method_squeeze" href="#method_squeeze">#</a> **squeeze:** `Array.prototype.squeeze()` **--- to do ---**

Move dimensions of length greater than 1 'to the front'.

Returns a new cube.

---

<a name="method_flip" href="#method_flip">#</a> **flip:** `Array.prototype.flip(dim = 0)` **--- to do ---**

Reverse the order of dimension `dim`.

Returns a new cube.

---

<a name="method_shuffle" href="#method_shuffle">#</a> **shuffle:** `Array.prototype.shuffle(dim = 0)` **--- to do ---**

Shuffle dimension `dim`.

Returns a new cube.

---

<a name="method_sample" href="#method_sample">#</a> **sample:** `Array.prototype.sample(dim = 0, ns = 1)` **--- to do ---**

Sample `ns` rows, columns or pages with replacement.

Returns a new cube.

---

<a name="method_roll" href="#method_roll">#</a> **roll:** `Array.prototype.roll(dim = 0, shift = 1)` **--- to do ---**

Circular shift dimension `dim` by `shift`. Use a negative `shift` to shift backwards.

Returns a new cube.

---

<a name="method_times" href="#method_times">#</a> **times:** `Array.prototype.times(dim = 0, mult = 2)` **--- to do ---**

Repeat along dimension `dim` `mult` times.

Returns a new cube.

---

<a name="method_to" href="#method_to">#</a> **to:** `Array.prototype.to(target)` **--- to do ---**

Repeat dimensions of the original array that have length 1 to match the shape of `target`. Dimensions of the original array that do not have length 1 must have the same length as the corresponding dimensions of `target`. 

Returns a new cube.

---

<a name="method_has_key" href="#method_has_key">#</a> **hasKey:** `Array.prototype.hasKey(dim = 0, k)` **--- to do ---**

If `k` is omitted, returns `true` if the original array has keys on dimension `dim`, otherwise returns `false`.

If `k` is passed, `hasKey` returns `true` if the original array has the key `k` on dimension `dim`, otherwise `hasKey` returns `false` &mdash; including when the dimension `dim` does not have keys.

`k` is the (potential) key or a 1-entry array containing the key.

(Note: `hasKey` cannot be used to test multiple keys; use e.g. `['a','b'].map(k => x.hasKey(0,k))` or `['a','b'].in(x.key())`)

---

<a name="method_concatenate" href="#method_concatenate">#</a> **--- to do ---**<br>
**r:** `Array.prototype.r(arg_0, arg_1, arg_2, ...)`<br>
**c:** `Array.prototype.c(arg_0, arg_1, arg_2, ...)`<br>
**p:** `Array.prototype.p(arg_0, arg_1, arg_2, ...)`

Concatenate rows (`r`), columns (`c`) or pages (`p`).

These methods have their own broadcasting rules. Specifically, the original array and any arguments that have length 1 on the given dimension are repeated to match arguments (or the original array) that do not have length 1 &mdash; these must all have the same length. Even non-singletons can be repeated. For example, in `[4,5,6].c([7,8].tp())`, the 'row vector' `[7,8].tp()` is stretched to have 3 rows.

Except on the given dimension, the original array and all arguments must have the same shape.

Any argument that is not an array behaves like a 1-entry array.

Returns a new cube.

---

<a name="method_which" href="#method_which">#</a> **which:** `Array.prototype.which(f)` **--- to do ---**

Vector indices of entries that satisfy a given condition.

If `f` is omitted, `which` returns the vector indices of the truthy entries.

If `f` is a function, it is called once for each entry of the original array. `f` is passed the entry, the vector index of the entry and the original array. If the returned value is truthy, the vector index is included in the returned array.

Notes:

* Entries are visited in vector index order.

* If `f` changes the values of still-to-be-visited entries, `which` will see the new values.

* It is sometimes more convenient (and can be faster) to do the 'test' before calling `which` rather than using `f` for the test. For example, `x.gt(5).which()` rather than `x.which(a => a > 5)`. 

Returns a new array.

---

<a name="method_order" href="#method_order">#</a> **order:** `Array.prototype.order(how = 'asc', ret = 'value')` **--- to do ---**

Sort entries.

The original array is treated as a vector; keys and labels are ignored.

`how` can be `'asc'` (ascending) or `'desc'` (descending). All entries of the original array must be of the same type:

* string: sorting is based on Unicode character values

* number: `order` throws an error if any entries are `NaN`

* date: `order` throws an error if any entries are invalid dates

* boolean: `true` is greater than `false`

Alternatively, `how` can be a 'comparison function': `order` will behave like the native array method [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) except that `order` returns a new array rather than sorting in place. When a comparison function is used, there are no type restrictions.

`ret` specifies what the returned array should contain:

* `'value'`: sorted entry values

* `'index'`: original indices of entries

* `'rank'`: ranks of entries

Returns a new array.

---

<a name="method_order_key" href="#method_order_key">#</a> **orderKey:** `Array.prototype.orderKey(dim = 0, how = 'asc', type = 'string')` **--- to do ---**

Sort dimension `dim` by its keys.

As with `order`, `how` can be `'asc'`, `'desc'` or a comparison function.

`type` specifies what type the string keys should be converted to for the purpose of sorting. Valid values are `'string'`,  `'number'` and `'date'`.

Returns a new cube.

---

<a name="method_each" href="#method_each">#</a> **each:** `Array.prototype.each(dim = 0, f)` **--- to do ---**

Apply the function `f` to each row, column or page.

`each`  loops over dimension `dim` applying  [[row|Getters-and-Setters#method_row]], [[col|Getters-and-Setters#method_row]] or [[page|Getters-and-Setters#method_row]] at each step and passing the returned subcube to `f`. `f` is also passed the row/column/page index or key and the original array.

Notes:

* The number of loop steps is fixed; changing the shape of the original array from inside `f` will not effect the number of loop steps.

* If `f` changes the still-to-be-visited entries of the original array or the keys or labels, subsequent applications of `f` will see the changes.

Returns the original array.

---

<a name="method_freq" href="#method_freq">#</a> **freq:** `Array.prototype.freq(dict = false)` **--- to do ---**

Count occurrences of each unique value. `===` is used to compare entries.

If `dict` is falsy, `freq` returns a 2-column matrix with column keys `'value'` and `'count'`.

If `dict` is truthy, `freq` returns a dictionary: the row keys are the values, the entries are the counts.

The rows of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

---
