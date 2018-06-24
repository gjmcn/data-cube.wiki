---

<a name="method_query" href="#method_query">#</a><br>
**rowQ:** `Array.prototype.rowQ(col = null, page = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colQ:** `Array.prototype.colQ(row = null, page = null)`<br>
**pageQ:** `Array.prototype.pageQ(row = null, col = null)`

**For simplicity, this section describes `rowQ`; the behavior generalizes to `colQ` and `pageQ` intuitively.**

A query has the following steps:

* `rowQ` creates a _query object_

* *modfiers* (methods of the query object) are used to modify the query

* `do` *resolves the query* and returns the result &mdash; a new cube

The arguments of `rowQ` are discussed with the `focal` and `use` modifiers below.

The modifiers are:

FOCAL AND FOCUS!!!!!!!!!!!!!!!!

Name | Description | Default behavior| 
|:--|:--|:--|
`focus` | focal column and page | first row/column/page
`use` | focal values | 
`where` | filter condition for focal values | if truthy
`order` | order rows | assume strings, ascending
`row` | indices/keys of rows to return<br>(only used with `colQ` or `pageQ`) | all
`col` | indices/keys of columns to return | all
`page` | indices/keys of pages to return | all
`top` | maximum number of rows to return | all
`return` | what to return | filtered rows
`do` | resolve query |

The order in which modifiers are called *is* important as discussed below.  

---

##### `focal`, `use`
Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or what to order it on) is based on a single value &mdash; its **current focal value**. The focal values can be:

* The vector associated with a given column and page of the original array. These are specified with the `focal` method; the first argument is the column index/key, the second is the page index/key. Omit an argument or pass `null` or `undefined` to use the first column/page.

* An explicit set of focal values can be supplied with the `use` method. There must be the same number of focal values as the original array has rows.

If neither of `focal` or `use` is called, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `col` nor `page` need be used with vectors and `page` need not be used with matrices.

`rowQ` calls `focal` automatically. For example

```js
//rows with truthy values in points column (and first page)
x.rowQ('points').where().do();

//same
x.rowQ().focal('points').where().do();
```


Notes:

* Call `focal` or `use` multiple times to use different focal values:
  ```js
  //rows with truthy in pass column and >50 in points column
  x.rowQ('pass').where().focus('points').where(v => v > 50).do();

  //rows with truthy in pass column, ordered by values in points column
  x.rowQ('pass').where().focus('points').order().do();
  ```

* Current choices are remembered. For example, if `page` is called then co`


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
* Use [[group|Basic#method_group]] for grouping.

* There is currently no method for database style joins.
