
---

<a name="method_query" href="#method_query">#</a> **query:** `Array.prototype.query(dim = '0, type = 'where', name_0, val_0, name_1, val_1, ...)` **--- to do ---**

`dim` is the dimension to query.

`type` indicates the query type. Valid values are `'where'`, `'by'` (order) and `'group'`.

All other arguments are passed as name-value option pairs. For example:

Options and query types are discussed in detail in the following sections.


????DOES QUERY ALWAYS RETURN A CUBE - EVEN FOR COUNTS?


### Options

The valid options are:

Name | Description | Default | 
|:--|:--|--:|
`'row'` | index/key of focal row | `null` (first row)
`'col` | index/key of focal column| `null` (first column)
`'page'` | index/key of focal page | `null` (first page)
`'sc'` | focal subcube type (`'full'`, `'core'`, or `'array'`)' |
`'ext'` | external focal values |
`'mod'` | modify query behavior |
`'ret'` | what to return |
`'top'` | maximum number of 'results' to return | `null` (all)

The order in which option pairs are passed is not important.

Notes:

* When an option is a function to be applied, it must be a singleton.

* To reuse options, use an array and spread syntax, e.g.
  ```js
  let ops = ['col', 'points', 'mod', '50'];
  x.query(0, 'where', ...ops);                   //rows with 50 in points column
  x.query(0, 'where', ...ops, 'ret', 'count');   //count rows
  ```

---

##### `'row'`, `'col'`, `'page'`, `'sc'`, `'ext'`
*Focal values* are fundamental to the behavior of `query`. Focal values are described for the case where `dim` is `0` here, but the idea generalizes to other dimensions intuitively.

Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or which group it belongs to) is based on a single value &mdash; its focal value. The focal values can be:

* The vector associated with a given column and page of the original array; these are specified using the `'col'` and `'page'` options.

* The subcube of the original array associated with a row. In this case, the `'sc'` option must be used to specify the type of subcube (see [[sc|Get-and-Set-Subcubes#method_sc]] for details) and the `'mod'` option must be a function (since each focal 'value' may not actually be single value).

* An external set of focal values can be supplied using the `'ext'` option. There must be the same number of focal values as the original array has rows.

Only one of the above approaches can be used in a single method call. If none of `'col'`, `'page'`, `'sc'` or `'ext'` is used, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `'col'` nor `'page'` need be used with vectors and `'page'` need not be used with matrices.

---

##### `'mod'`
The default behavior for a given query type can be modified using the `'mod'` option. Details for individual query types are given below, but the general approach is to use one or more values for simple modifications, and a function for anything else. For example, assuming that `x` is a matrix that has a column with the key `points`:

```js
// select rows with a truthy value in the points column
x.query(0, 'where', 'col', 'points');

//select rows with 50 in the points column (uses ===)
x.query(0, 'where', 'col', 'points', 'mod', 50);

//select rows with 50, 60 or 70 in the points column
x.query(0, 'where', 'col', 'points', 'mod', [50,60,70]);

//select rows with less than 50 in the points column
x.query(0, 'where', 'col', 'points', 'mod', v => v < 50);
```

---

##### `'ret'`, `'top'`
The `'ret'` option specifies what to return; `'top'` specifies how many of them. For example:

```js
// count rows with exactly 50 in the pointscolumn
x.query(0, 'where', 'col', 'points', 'top', 10);

// return (up to) first 10 rows with exactly 50 points
x.query(0, 'where', 'col', 'points', 'top', 10);

// group on country column, return (up to) first 3 countries
x.query(0, 'group', 'col', 'country', 'top', 3);
```

The permitted values of `'ret'` depend on the query type.

---



---

### Query Types

##### 



### Notes

* There is currently no dedicated method for binning rows, columns or pages. Use a group query for now, e.g.

  ```js
  x.query(0, 'group',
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
