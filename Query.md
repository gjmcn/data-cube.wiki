---

<a name="method_query" href="#method_query">#</a><br>
**rowQ:** `Array.prototype.rowQ(ops)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colQ:** `Array.prototype.colQ(ops)`<br>
**pageQ:** `Array.prototype.pageQ(ops)`

These methods have a distinctive feel. In particular:

* A single 'options object' is passed as an argument.

* Multiple tasks can be combined into a single 'query'. For example: select rows where a given condition is satisfied, order the results, return the top 5 rows only.

The possible options (i.e. properties of an options object) are:

Name | Description | Default (`undefined`)| 
|:--|:--|:--|
`row` | index/key of focal row | first row
`col` | index/key of focal column| first column
`page` | index/key of focal page | first page
`subcube` | focal subcube type (`'full'`, `'core'`, or `'array'`) |
`ext` | external focal values |
`where` | selection condition | select if truthy
`group` | how to group selected rows/columns/pages | no groups
`order` | how to order selected rows/columns/pages | as appear in calling array
`result` | what to return | selected rows/columns/pages
`top` | maximum number of rows/columns/pages to return | all

**The following sections describe the individual options in the context of `rowQ`; the behavior of options generalizes to `colQ` and `pageQ` intuitively.**

---

##### `row`, `col`, `page`, `subcube`, `ext`
Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or which group it belongs to) is based on a single value &mdash; its **focal value**. The focal values can be:

* The vector associated with a given column and page of the original array; these are specified using the `col` and `page` options.

* The subcube of the original array associated with a row. In this case, the `subcube` option must be used to specify the type of subcube (`full`, `core` or `array` &mdash; see [[subcube|Get-and-Set-Subcubes#method_subcube]] for details) and the `where` option must be a function (since each focal 'value' is actually a subcube).

* An external set of focal values can be supplied using the `ext` option. There must be the same number of focal values as the original array has rows.

Only one of the above approaches can be used in a single method call. If none of `col`, `page`, `subcube` or `ext` is used, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `col` nor `page` need be used with vectors and `page` need not be used with matrices.

---

##### `where`

The `where` option specifies how rows are selected:

* omitted or `undefined`:  truthy focal value

* singleton: focal value equal to (`===`) value of `where`

* array: focal value equal to any value in the array

* function: focal value, row index/key and calling array passed to function; row selected if function returns truthy

Examples:

```js
//select rows with a truthy value in the points column
x.rowQ({col: 'points'});

//select rows with 50 in the points column
x.rowQ({col: 'points', where: 50});

//select rows with 50, 60 or 70 in the points column
x.rowQ({col: 'points', where: [50,60,70]});

//select rows with less than 50 in the points column
x.rowQ({col: 'points', where: v => v < 50});
```

---

##### `group`

The `group` option specifies how selected rows are grouped:

* omitted or `undefined`: no grouping

* `true`: `rowQ` returns an array where each entry contains a subcube (or array or count depending on `result`) of rows in the same group

* function: focal value, row index/key and calling array passed to function; (selected) rows grouped on returned values (`rowQ` returns an array as when `group` is `true`)

Examples:

```js
//group based on entries in the pass column
x.rowQ({col: 'pass', group: true});

//group (bin) on entries in the points column
x.rowQ({
  col: 'points',
  group: pts => {
    if      (pts < 20) return '0-19';
    else if (pts < 50) return '20-49';
    else               return '50+';
  }
});
```

---

##### `order`

The `order` option specifies how selected rows are ordered:

* omitted or `undefined`: as appear in calling array

* `'asc'` or `'desc'`: ascending or descending &mdash; see [[order|Basic#method_order]] 

* function: comparison function for focal values &mdash; see the native [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) method

---

##### `result`
The `result` option specifies what to return. Omit this option (or pass `undefined`) to get the selected rows, columns or pages. Alternatively, pass `'posn'` or `'count'`:

```js
// rows with a truthy value in the pass column
x.rowQ({col: 'pass'});

// row indices/keys of selected rows
x.rowQ({col: 'pass', result: 'posn'});

// count rows with a truthy value in the pass column
x.rowQ({col: 'pass', result: 'count'});
```

---

##### `top`

The `top` option specifies the maximum number of rows to return:

```js
// up to first 10 rows with a truthy value in the pass column
x.rowQ({col: 'pass', top: 10});
```

---

### Notes

* A single query cannot use different sets of focal values; use multiple queries:

  ```js
  x.rowQ({col: 'pass'}).rowQ({col: 'points', order: 'asc'});
  ```

* There is currently no method for database style joins.
