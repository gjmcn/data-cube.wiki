---

<a name="method_query" href="#method_query">#</a><br>
**rowQ:** `Array.prototype.rowQ(name0, val0, name1, val1, ...)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colQ:** `Array.prototype.colQ(name0, val0, name1, val1, ...)`<br>
**pageQ:** `Array.prototype.pageQ(name0, val0, name1, val1, ...)`

Query methods are passed 'option pairs' as arguments: `name0`, `val0`, `name1`, `val1`. The valid options are:

Name | Description | Default | 
|:--|:--|:--|
`'row'` | index/key of focal row | `null` (first row)
`'col` | index/key of focal column| `null` (first column)
`'page'` | index/key of focal page | `null` (first page)
`'subcube'` | focal subcube type (`'full'`, `'core'`, or `'array'`) |
`'ext'` | external focal values |
`'cond'` | selection condition | `'null`' (select if truthy)
`'group'` | how to group selected rows/columns/pages | `null` (no groups)
`'order'` | how to order selected rows/columns/pages | `null` (as appear in calling array) 
`'ret'` | what to return | `'full'` (retain shape, keys and labels)
`'top'` | maximum number of rows/columns/pages to return | `null` (all)

The individual options are discussed in detail below.

Notes:

* Neither option names nor values are broadcast.

* The order in which option pairs are passed is not important.

* To reuse options in different queries, use an array and spread syntax, e.g.
  ```js
  let ops = ['col', 'points', 'cond', '50'];
  x.rowQ(...ops);                   //rows with 50 in points column
  x.rowQ(...ops, 'ret', 'count');   //number of rows with 50 in points column 
  ```

<br>

**The following sections describe the individual options in the context of `rowQ`; the behavior of options generalizes to `colQ` and `pageQ` intuitively.**

---

##### `'row'`, `'col'`, `'page'`, `'subcube'`, `'ext'`
Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or which group it belongs to) is based on a single value &mdash; its **focal value**. The focal values can be:

* The vector associated with a given column and page of the original array; these are specified using the `'col'` and `'page'` options.

* The subcube of the original array associated with a row. In this case, the `'subcube'` option must be used to specify the type of subcube (`'full'`, `'core'` or `'array'` &mdash; see [[subcube|Get-and-Set-Subcubes#method_subcube]] for details) and the `'cond'` option must be a function (since each focal 'value' is actually a subcube).

* An external set of focal values can be supplied using the `'ext'` option. There must be the same number of focal values as the original array has rows.

Only one of the above approaches can be used in a single method call. If none of `'col'`, `'page'`, `'subcube'` or `'ext'` is used, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `'col'` nor `'page'` need be used with vectors and `'page'` need not be used with matrices.

---

##### `'cond'`

The `'cond'` option specifies how rows are selected:

* omitted, `null` or `undefined`:  truthy focal value

* singleton: focal value equal to (`===`) value of `'cond'`

* array: focal value equal to any value in the array

* function: focal value, row index/key and calling array passed to function; row selected if function returns truthy

Examples:

```js
// select rows with a truthy value in the points column
x.rowQ('col', 'points');

//select rows with 50 in the points column
x.rowQ('col', 'points', 'cond', 50);

//select rows with 50, 60 or 70 in the points column
x.rowQ('col', 'points', 'cond', [50,60,70]);

//select rows with less than 50 in the points column
x.rowQ('col', 'points', 'cond', v => v < 50);
```

---

##### `'group'`

The `'group'` option specifies how selected rows are grouped:

* omitted, `null` or `undefined`: no grouping

* `true`: `rowQ` returns an array where each entry contains a subcube (or array or count depending on `'ret'`) of rows in the same group

* function: focal value, row index/key and calling array passed to function; (selected) rows grouped on returned values (`rowQ` returns an array as when `'group'` is `true`)

Examples:

```js
//group based on entries in the pass column
x.rowQ('col', 'pass', 'group', true);

//group (bin) on entries in the points column
x.rowQ(
  'col', 'points',
  'group', pts => {
    if      (pts < 20) return '0-19';
    else if (pts < 50) return '20-49';
    else               return '50+';
  }
);
```

---

##### `'order'`

The `'order'` option specifies how selected rows are ordered:

* omitted, `null` or `undefined`: as appear in calling array

* `'asc'` or `'desc'`: ascending or descending &mdash; see [[order|Basic#method_order]] 

* function: comparison function for focal values &mdash; see the native [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) method

---

##### `'ret'`
The `'ret'` option specifies the type of subcube to return: `'full'` (default), `'core'` or `'array'` (see [[subcube|Get-and-Set-Subcubes#method_subcube]] for details) or alternatively, `'ret'` can be `'posn'` or `'count'`:

```js
// rows with a truthy value in the pass column
x.rowQ('col', 'pass');

// returned cube has no keys or labels
x.rowQ('col', 'pass', 'ret', 'core');

// row indices/keys of selected rows
x.rowQ('col', 'pass', 'ret', 'posn');

// count rows with a truthy value in the pass column
x.rowQ('col', 'pass', 'ret', 'count');
```

---

##### `'top'`

The `'top'` option specifies the maximum number of rows to return:

```js
// up to first 10 rows with a truthy value in the pass column
x.rowQ('col', 'pass', 'top' 10);
```

---

### Notes

* A single query cannot use different sets of focal values; use multiple queries:

  ```js
  x.rowQ('col', 'pass').rowQ('col', 'points', 'order', 'asc');
  ```

* There is currently no method for binning rows, columns or pages. Use a group query for now.

* There is currently no method for database style joins.
