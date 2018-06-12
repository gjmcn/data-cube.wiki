### Query Options

Query methods are passed 'option pairs' as arguments: `name0`, `val0`, `name1`, `val1`. The valid options are:

Name | Description | Default | 
|:--|:--|:--|
`'row'` | index/key of focal row | `null` (first row)
`'col` | index/key of focal column| `null` (first column)
`'page'` | index/key of focal page | `null` (first page)
`'sc'` | focal subcube type (`'full'`, `'core'`, or `'array'`) |
`'ext'` | external focal values |
`'mod'` | modify query behavior |
`'ret'` | what to return | `'full'` (retain shape, keys and labels)
`'top'` | maximum number of rows/columns/pages to return | `null` (all)

The individual options are discussed in detail below.

Neither option names nor values are broadcast.

The order in which option pairs are passed is not important.

To reuse options in different queries, use an array and spread syntax, e.g.

```js
let ops = ['col', 'points', 'mod', '50'];
x.rowWhere(...ops);                   //rows with 50 in points column
x.rowWhere(...ops, 'ret', 'count');   //number of rows with 50 in points column 
```

---

##### `'row'`, `'col'`, `'page'`, `'sc'`, `'ext'`
*Focal values* are fundamental to the behavior of `query`. Focal values are described for the case where `dim` is `0` here, but the idea generalizes to other dimensions intuitively.

Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or which group it belongs to) is based on a single value &mdash; its focal value. The focal values can be:

* The vector associated with a given column and page of the original array; these are specified using the `'col'` and `'page'` options.

* The subcube of the original array associated with a row. In this case, the `'sc'` option must be used to specify the type of subcube (`'full'`, `'core'` or `'array'` &mdash; see [[sc|Get-and-Set-Subcubes#method_sc]] for details) and the `'mod'` option must be a function (since each focal 'value' may not actually be single value).

* An external set of focal values can be supplied using the `'ext'` option. There must be the same number of focal values as the original array has rows.

Only one of the above approaches can be used in a single method call. If none of `'col'`, `'page'`, `'sc'` or `'ext'` is used, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `'col'` nor `'page'` need be used with vectors and `'page'` need not be used with matrices.

---

##### `'mod'`
The default behavior for a given query type can be modified using the `'mod'` option. Details for individual methods are given below, but the general approach is to use one or more values for simple modifications, and a function for anything else:

```js
// select rows with a truthy value in the points column
x.rowWhere('col', 'points');

//select rows with 50 in the points column (uses ===)
x.rowWhere('col', 'points', 'mod', 50);

//select rows with 50, 60 or 70 in the points column
x.rowWhere('col', 'points', 'mod', [50,60,70]);

//select rows with less than 50 in the points column
x.rowWhere('col', 'points', 'mod', v => v < 50);
```

---

##### `'ret'`
The `'ret'` option specifies what to return. `ret` can be `'count'` or specify the type of subcube to return: `'full'`, `'core'` or `'array'` (see [[sc|Get-and-Set-Subcubes#method_sc]] for details):

```js
// rows with a truthy value in the `'pass'` column
x.rowWhere('col', 'pass');

// returned cube has no keys or labels
x.rowWhere('col', 'pass', 'ret', 'core');

// count pass rows
x.rowWhere('col', 'pass', 'ret', 'count');
```

---

##### `'top'`

`'top'` specifies the maximum number of rows, columns or pages to return:

```js
// up to first 10 rows with a truthy value in the `'pass'` column
x.rowWhere('col', 'pass', 'top' 10);
```

---

### Query Methods

---

<a name="method_where" href="#method_where">#</a><br>
**rowWhere:** `Array.prototype.rowWhere(name0, val0, name1, val1, ...)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colWhere:** `Array.prototype.colWhere(name0, val0, name1, val1, ...)`<br>
**pageWhere:** `Array.prototype.pageWhere(name0, val0, name1, val1, ...)`

Select rows (or column or pages) based on their focal values and the `mod` option:

* `mod` omitted or `undefined`:  truthy focal value

* `mod` a singleton: focal value equal to (`===`) value of `mod`

* `mod` an array: focal value equal to any value in the array

* `mod` a function: focal value, row index and calling array passed to function; row selected if function returns truthy

---

<a name="method_by" href="#method_by">#</a><br>
**rowBy:** `Array.prototype.rowBy(name0, val0, name1, val1, ...)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colBy:** `Array.prototype.colBy(name0, val0, name1, val1, ...)`<br>
**pageBy:** `Array.prototype.pageBy(name0, val0, name1, val1, ...)`

Order the rows (or columns or pages). 

If the `mod` option is a function, it is used to compare focal values &mdash; see the native [sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) method for details.

Returns a new cube or array (assuming `ret` is not `'count'`); the calling array is not modified.

---

<a name="method_group" href="#method_group">#</a><br>
**rowGroup:** `Array.prototype.rowGroup(name0, val0, name1, val1, ...)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colGroup:** `Array.prototype.colGroup(name0, val0, name1, val1, ...)`<br>
**pageGroup:** `Array.prototype.pageGroup(name0, val0, name1, val1, ...)`

!HERE!!!!!!!!!!!!!!!!!!!!!!!!1

---

### Notes

* There is currently no method for binning rows, columns or pages. Use a group query for now, e.g.

  ```js
  x.rowGroup(
    'col', 'points',
    'mod', v => {
      if      (v < 20) return '0-19';
      else if (v < 50) return '20-49';
      else             return '50+';
    },
    'ret', 'count'
  );
  ```

* There is currently no method for database style joins.
