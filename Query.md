To use these methods, the original array must have at least one column and exactly one page.

The first argument of each query method specifies one or more *focal columns* of the original array. Indices (positive or negative) or keys can be used to specify focal columns.

---

### Sort-Based

---

<a name="method_by" href="#method_by">#</a> **by:** `Array.prototype.by(focal = 0, how = 'asc')` **--- to do ---**

Sort rows based on the focal columns in `focal`.

`focal` can be a single column index/key or an array.

`how` can be `'asc'` (ascending) or `'desc'` (descending) or a comparison function (see [[order|Basic#method_order]]). Each focal column is subject to the type constraints enforced by `order`. The constraints only apply within focal columns that do not use a comparison function and different focal columns can be of different types.

`how` is broadcast to the length of `focal`.

Returns a new cube.

---

<a name="method_bin" href="#method_bin">#</a> **bin:** `Array.prototype.bin(focal = null, limits, ret = 'tally', format)` **--- to do ---**

Bin rows.

`focal` specifies the columns to be binned. `focal` can be a single column index/key or an array. If `focal` is `null`, all columns are included.

`limits` is an array of bin limits. The first bin includes its lower and upper limits; the other bins include their upper limit, but not their lower limit.

The entries of the focal columns and those of `limits` are treated as numbers and must not convert to `NaN`. Note that `bin` _can_ be used with dates since it is natural to convert dates to numbers for binning.

`ret` specifies what to return:

* `'tally'`: rows represent bins; columns represent focal columns; entries are bin counts

* `'bin'`: rows correspond to the original array; columns correspond to focal columns; entries are bin descriptions (see below)

* `'index'`: as `'bin'`, but entries are bin indices

When `ret` is `'tally'` or `'bin'`, each bin is described by a string. Pass a function as `format` to use a custom description. `format` is passed the lower bin limit, the upper bin limit and the bin index; the returned value is used as the description. The original limits are passed to `format`, i.e. before they are converted to numbers.

---

### String Equality-Based

These methods are based on string equality: entries are converted to strings and compared using `===`.

Note: string equality is not used by `where`, `$where`, `unless` or `$unless` when the `allow` argument is a function.

---

<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(focal = 0, allow)` **--- to do ---**

Filter rows using the focal column `focal`.

If `allow` is a function, it is evaluated once for each entry in the focal column. The function is passed the entry, the row index and the original array; the corresponding row is selected if the returned value is truthy.

If `allow` is not a function, rows of the original array with focal column entries string-equal to `allow` are selected. If `allow` is an array, rows of the original array with focal column entries string-equal to any entry of `allow` are selected.

Returns a new cube. The order of selected rows is preserved.

---

<a name="method_set_where" href="#method_set_where">#</a> **$where:** `Array.prototype.$where(focal = 0, allow, val)` **--- to do ---**

Set entries of the focal column `focal` for selected rows (see `where`).

If `val` is a function, it is evaluated once for each selected row. The function is passed the focal column entry, the row index and the original array. The returned value is used as the new value of the focal column entry.

If `val` is not a function, it is used as the new value(s). `val` is broadcast to the length of `allow`: if `val` is a 1-entry array or a non-array, the same 'new value' is used for the focal column entries of all selected rows; if `val` has the same number of entries as `allow`, a different new value is associated with each entry of `allow`.

Returns the modified cube.

---

<a name="method_unless" href="#method_unless">#</a> **unless:** `Array.prototype.unless(focal = 0, allow)` **--- to do ---**

Filter rows.

Same as `where` except that:

* If `allow` is a function, rows are selected if the returned value is falsy.

* If `allow` is not a function, rows are selected if their focal column entries are not string-equal to `allow` (or any entries of `allow` if it is an array).

Returns a new cube.

---

<a name="method_set_unless" href="#method_set_unless">#</a> **$unless:** `Array.prototype.$unless(focal = 0, allow, val)` **--- to do ---**

Set entries of the focal column `focal` for selected rows (see `unless`).

`val` behaves as in `$where`, except that with `$unless`, `val` cannot be an array with multiple entries.

Returns the modified cube.

---

<a name="method_count" href="#method_count">#</a> **count:** `Array.prototype.count(focal = null)` **--- to do ---**

Count occurrences of each unique value in the focal columns `focal`.

`focal` can be a single column index/key or an array. If `focal` is `null`, all columns are included.

The rows of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(focal = 0, ret = 'group')` **--- to do ---**

Group rows on the focal columns in `focal`.

`focal` can be a single column index/key or an array with up to 3 entries.

A 'group' is a subset of rows of the original array the have string-equal entries in all focal columns. The subcube associated with a group does not include the focal columns.

`ret` specifies what each entry of the returned cube contains:

* `'group'`: the group (subcube)

* `'tally'`: the number of rows in the group

* if `ret` is a function, it is passed the group and the corresponding values of the focal columns (as strings); the returned value is used as the entry

Within groups, the original row order is preserved. However, the rows, columns and pages of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

(Note: `group` throws an error if a focal column has an empty string as its key &mdash; `group` uses the focal column keys as dimension labels for the returned cube, but labels cannot be empty strings.)

---

<a name="method_partition" href="#method_partition">#</a> **partition:** `Array.prototype.partition(category, ret = 'group')` **--- to do ---**

Partition rows into groups.

As `group`, but uses `category` to group the rows of the original array (rather than some columns of the array itself).

`category` must have 1, 2 or 3 columns and the same number of rows as the original array. The rows of `category` correspond to the rows of the original array.

Notes:

* As with `group`, `ret` can be  `'group'` or a function. `ret` cannot be `'tally'` since e.g. `x.partition(category, 'tally')` would have no dependence on `x` &mdash; use e.g. `category.group([0,1,2], 'tally')` for this.

* Use `partition` and `bin` to partition rows based on bin limits, e.g. `x.partition(x.bin(focal, limits, 'index'))`. 

---

<a name="method_merge" href="#method_merge">#</a> **merge:** `Array.prototype.merge(focal, b, focal_b, ops = {join: 'inner', leftPrefix: '', rightPrefix: ''})` **--- to do ---**

Join the original array and `b` on columns `focal` and `focal_b` respectively.

Pass `undefined` as `focal` or `focal_b` to use the row keys of the respective cube as the focal column. The row indices are used if the cube has no row keys.

The 'options' object `ops` can have the following properties:

* `join`: type of join; valid values are `'inner'`, `'left'`, `'right'`, `'outer'` and `'cross'` (for `'cross'`, `focal` and `focal_b` are neither used nor checked)

* `leftPrefix`: column keys of the original array are given this prefix in the returned cube

* `rightPrefix`: column keys of `b` are given this prefix in the returned cube

Notes:

* Typically, one of the focal columns will have unique entries (no two entries will be string-equal to each other), but this is not a requirement.

* If the join type is `'cross'`, the row order of the original array and of `b` are preserved in the returned cube. This is not guaranteed for other types of join so sort the rows explicitly if required.

* The prefix options can be used to avoid a duplicate key error when the original array and `b` have an identical column key.

* If the join type is `'inner'` or `'left'` and `focal_b` is `undefined` (i.e. the row keys are used as the focal column), the returned cube inherits the row keys and label of the original array.

Returns a new cube.

---