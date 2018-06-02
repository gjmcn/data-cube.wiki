
---

<a name="method_query" href="#method_query">#</a> **query:** `Array.prototype.query(dim = '0, type = 'where', name_0, val_0, name_1, val_1, ...)` **--- to do ---**

`dim` indicates which dimension to query  CAN USE WORDS!!!!!!!!!!!!!!!!!!!!!





Each pair of arguments if referred to as an *option*. The valid option names are:

Name | Description | Default | 
|:--|:--|--:|
`row` | focal row| | first row
`col` | focal column| | first column
`page` | focal page | first page
`sc` | focal subcube type (`'full'`, `'core'`, or `'array'`)' |
`ext` | external focal values |
`mod` | modifier |
`ret` | return |




#### Query Type

The first 'option pair' are more special (and are really ) passed is special:

* it must be used (it is not optional!)

* the name indicates the dimesion to qiery



establishes the query dimension and query type. This is the only option that must be used and the only option where 

In contrast, other opions are 



Notes:

* The `

* As would expected, default values are used if an option is omitted or `undefined`.

* [[Singleton arguments|Arguments]] are processed in the usual way.

* When an option is a function to be applied, it must be a singleton.

* To reuse options, use an array and spread syntax, e.g.
  ```js
  let ops = ['col', 'points', 'mod', '50'];
  x.rowWhere(...ops);                  //rows where column 'points' is 50
  x.rowWhere(...ops, 'count', true);   //count rows 
  ```




```js
//count rows of x where column 'points' has value 50 
x.rowWhere('col', 'points', 'mod', '50', 'count', true);
```





### Focal Values
The idea of *focal values* is fundamental to how query methods work. Focal values are described in the context of row-based methods here, but the idea generalizes to other dimensions intuitively.

Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or which group it belongs to) is based on a single value &mdash; its focal value. The focal values can be:

* The vector associated with a given column and page of the original array; these are specified using the `col` and `page` options.

* The subcube of the original array associated with a row. In this case, the `sc` option must be used to specify the type of subcube (see [[sc|Get-and-Set-Subcubes#method_sc]] for details) and the `func` option must be used (since each focal 'value' may not actually be single value).

* An external set of focal values can be supplied using the `ext` option. There must be the same number of focal values as the original array has rows.

Only one of the above approaches can be used in a single method call. If none of `col`, `page`, `sc` or `ext` is used, the entries in the first column and first page are used. Consequently, neither `col` nor `page` need be used with vectors and `page` need not be used with matrices.

### `mod`
The default behavior of methods can be modified using the `mod` option. Details are given in the documentation for each method, but the general approach is to use one or more values for simple modifications, and a (singleton) function for anything else. For example, `rowWhere` will select rows with truthy focal values by default, but if `mod` is:

* `50`, rows with a focal value of `50` are selected

* `[50, 60, 70]`, rows with a focal value of `50`, `60` or `70` are selected

* `v => v < 50`, rows with a focal value of less than `50` are selected

### `ret`
The `ret` option specifies what to return. The permitted values depend on the method, but
(in addition to the default behavior associated with `undefined`) `'count'` is always permitted. ???????? This behaves intuit number of rows, columns or pages selected; for `rowGroup`, `colGroup` and `pageGroup`), the number in each group





always default, count and function


## Methods

---

<a name="method_where" href="#method_where">#</a> **--- to do ---**<br>
**rowWhere:** `Array.prototype.rowWhere(ops)`<br>
**colWhere:** `Array.prototype.colWhere(ops)`<br>
**pageWhere:** `Array.prototype.pageWhere(ops)`

Get rows, columns or pages where the focal value `v` satisfies the given condition:

`mod` | condition
|:--|:--|
omitted | `v` is truthy
function | function returns truthy when passed `v`
otherwise | `v` equal (`===`) to `mod`; or to any entry of `mod` if it is an array









---

## Notes

* There is (as yet) no dedicated method for binning rows, columns or pages. Use `group` for binning, e.g.

  ```js
  x.rowGroup({
    col: 'age',
    count: true, 
    func: v => {
      if      (v < 20) return '0-19';
      else if (v < 70) return '20-69';
      else             return '70+';
    }
  ));
  ```

* There is currently no method for database style joins.






//----------------------OLD----------------------------------

To use these methods, the original array must have at least one column and exactly one page.

The first argument of each query method specifies one or more *focal columns* of the original array.

---

### Sort-Based

---

<a name="method_by" href="#method_by">#</a> **by:** `Array.prototype.by(focal = 0, how = 'asc')` **--- to do ---**

Sort rows based on the focal columns in `focal`.

`how` can be `'asc'` (ascending) or `'desc'` (descending) or a comparison function (see [[order|Basic#method_order]]). Each focal column is subject to the type constraints enforced by `order`. The constraints only apply within focal columns that do not use a comparison function and different focal columns can be of different types.

`how` is broadcast to the length of `focal`.

Returns a new cube.

---

<a name="method_bin" href="#method_bin">#</a> **bin:** `Array.prototype.bin(focal = null, limits, ret = 'tally', format)` **--- to do ---**

Bin rows.

`focal` specifies the columns to be binned. If `focal` is `null`, all columns are included.

`limits` is an array of bin limits. The first bin includes its lower and upper limits; the other bins include their upper limit, but not their lower limit.

The entries of the focal columns and those of `limits` are treated as numbers and must not convert to `NaN`. Note that `bin` _can_ be used with dates since it is natural to convert dates to numbers for binning.

`ret` specifies what to return:

* `'tally'`: rows represent bins; columns represent focal columns; entries are bin counts

* `'bin'`: rows correspond to the original array; columns correspond to focal columns; entries are bin descriptions (see below)

* `'index'`: as `'bin'`, but entries are bin indices

When `ret` is `'tally'` or `'bin'`, each bin is described by a string. Pass a function as `format` to use a custom description. `format` is passed the lower bin limit, the upper bin limit and the bin index; the returned value is used as the description. The original limits are passed to `format`, i.e. before they are converted to numbers.

---

### Equality-Based

All equality tests use `===`.

---

<a name="method_where" href="#method_where">#</a> **where:** `Array.prototype.where(focal = 0, allow)` **--- to do ---**

Filter rows using the focal column `focal`.

If `allow` is a function (must be a singleton), it is evaluated once for each entry in the focal column. The function is passed the entry, the row index/key and the original array; the corresponding row is selected if the returned value is truthy.

If `allow` is not a function, rows of the original array with focal column entries equal to any entry of `allow` are selected.

Returns a new cube. The order of selected rows is preserved.

---

<a name="method_set_where" href="#method_set_where">#</a> **$where:** `Array.prototype.$where(focal = 0, allow, val)` **--- to do ---**

Set entries of the focal column `focal` for selected rows (see `where`).

If `val` is a function, it is evaluated once for each selected row. The function is passed the focal column entry, the row index/key and the original array. The returned value is used as the new value of the focal column entry.

If `val` is not a function, it is used as the new value(s). `val` is broadcast to the length of `allow`.

Returns the modified cube.

---

<a name="method_unless" href="#method_unless">#</a> **unless:** `Array.prototype.unless(focal = 0, allow)` **--- to do ---**

Filter rows.

Same as `where` except that:

* If `allow` is a function, rows are selected if the returned value is falsy.

* If `allow` is not a function, rows of the original array with focal column entries not equal to any entry of `allow` are selected.

Returns a new cube.

---

<a name="method_set_unless" href="#method_set_unless">#</a> **$unless:** `Array.prototype.$unless(focal = 0, allow, val)` **--- to do ---**

Set entries of the focal column `focal` for selected rows (see `unless`).

`val` behaves as in `$where`, except that with `$unless`, `val` must be a singleton.

Returns the modified cube.

---

<a name="method_count" href="#method_count">#</a> **count:** `Array.prototype.count(focal = null)` **--- to do ---**

Count occurrences of each unique value in the focal columns `focal`.

If `focal` is `null`, all columns are included.

The rows of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

---

<a name="method_group" href="#method_group">#</a> **group:** `Array.prototype.group(focal = 0, ret = 'group')` **--- to do ---**

Group rows on the focal columns in `focal`.

`focal` can have up to 3 entries.

A 'group' is a subset of rows of the original array that have equal entries in all focal columns. The subcube associated with a group does not include the focal columns.

`ret` specifies what each entry of the returned cube contains:

* `'group'`: the group (subcube)

* `'tally'`: the number of rows in the group

* if `ret` is a function, it is passed the group and the corresponding values of the focal columns; the returned value is used as the entry

Within groups, the original row order is preserved. However, the rows, columns and pages of the returned cube are not guaranteed to be in any particular order; sort them explicitly if required.

(Note: `group` throws an error if a focal column has a key that converts to an empty string &mdash; `group` uses the focal column keys as dimension labels for the returned cube, but labels cannot be empty strings.)

---

<a name="method_factor" href="#method_factor">#</a> **factor:** `Array.prototype.factor(category, ret = 'group')` **--- to do ---**

Partition rows into groups.

As `group`, but uses `category` to group the rows of the original array (rather than some columns of the original array itself).

`category` must have 1, 2 or 3 columns and the same number of rows as the original array. The rows of `category` correspond to the rows of the original array.

Notes:

* As with `group`, `ret` can be  `'group'` or a function. `ret` _cannot_ be `'tally'` since e.g. `x.factor(category, 'tally')` would have no dependence on `x` &mdash; use e.g. `category.group([0,1,2], 'tally')` for this.

* Use `factor` and `bin` to partition rows into bins, e.g. `x.factor(x.bin(focal, limits, 'bin'))`. 

---

<a name="method_merge" href="#method_merge">#</a> **merge:** `Array.prototype.merge(focal, b, focal_b, ops)` **--- to do ---**

Join the original array and `b` on columns `focal` and `focal_b` respectively.

Pass `undefined` as `focal` or `focal_b` to use the row indices/keys of the respective cube as the focal column.

If passed, `ops` must be an object. It can have the following properties:

* `join`: join type; valid values are `'inner'` (default), `'left'`, `'right'`, `'outer'` and `'cross'` (for `'cross'`, the values of `focal` and `focal_b` are ignored).

* `leftPrefix`: column indices/keys of the original array are given this prefix in the returned cube. No prefix is used by default.

* `rightPrefix`: column indices/keys of `b` are given this prefix in the returned cube. No prefix is used by default.

Notes:

* Typically, one of the focal columns will have unique entries, but this is not a requirement.

* If the join type is `'cross'`, the row order of the original array and of `b` are preserved in the returned cube. This is not guaranteed for other types of join so sort the rows explicitly if required.

* If either `leftPrefix` or `rightPrefix` is used, the returned cube will have string column keys.

* `leftPrefix` and `rightPrefix` can be used to avoid a duplicate key error when the original array and `b` have one or more identical column keys.

* The returned cube does not have row keys. The row keys (if they exist) of both the original array and of `b` are included as extra columns. If the returned cube has column keys, the row labels of the original array and of `b` are used as the column keys for the extra columns; if these labels do not exist, the strings `'left_row'` and `'right_row'` are used.

Returns a new cube.

---