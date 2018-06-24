---

<a name="method_query" href="#method_query">#</a><br>
**rowQ:** `Array.prototype.rowQ(col = null, page = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colQ:** `Array.prototype.colQ(row = null, page = null)`<br>
**pageQ:** `Array.prototype.pageQ(row = null, col = null)`

**For simplicity, this section describes `rowQ`; the behavior generalizes to `colQ` and `pageQ` intuitively.**

A query has the following steps:

* `rowQ` creates a _query object_

* *modfiers* (methods of the query object) are used to modify the query

!!!!!HERE - DO USE FINAL CALL TO SELECT COLS AND PAGES IF REQD (SO REMOVE ROW COL PAGE), BUT WHAT CALL?
DO SEL SELECT GET ... ?

* select the required columns and pages by calling `sel`

The arguments of `rowQ` are discussed with the `focus` and `use` modifiers below.

The modifiers are summarized in the following table and discussed in detail below.

Name | Description | Default behavior| 
|:--|:--|:--|
`focus` | focal column and page | first row/column/page
`use` | explicit focal values | 
`sift` | filter focal values | truthy
`unique` | unique focal values
`order` | order rows | assume strings, ascending
`top` | maximum number of rows to return | all
`return` | what to return | rows
`sel` | select columns and pages | all

Notes

* The order in which modifiers are passed *is* important &mdash; the modifiers are applied in this order.

* The same modifier can be used multiple times.

* As with other DataCube methods, a non-array argument is equivalent to a 1-entry array. The arguments of modifiers are not broadcast.

* `rowQ` returns a new cube unless `return('count')` is used &mdash; in which case a number is returned.

* `rowQ` is not used for grouping; use [[group|Basic#method_group]].

---

##### `focus`, `use`
Each row of a cube may have multiple entries since the cube may have multiple columns and pages. However, any decision about a row (e.g. whether to select it or what to order it on) is based on a single value &mdash; its **current focal value**. The focal values can be:

* The vector associated with a given column and page of the original array. These are specified using the `focus` method; the first argument is a column index/key, the second is the page index/key. Omit an argument or pass `null` or `undefined` to use the first column/page.

* An explicit set of focal values can be supplied with the `use` method. There must be the same number of focal values as the original array has rows.

If neither of `focus` or `use` is called, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `col` nor `page` need be used with vectors and `page` need not be used with matrices.

`rowQ` calls `focus` automatically:

```js
//rows with truthy value in pass column (first page)
x.rowQ('pass').sift().sel();

//same
x.rowQ.focus('pass').sift().sel();
```

Call `focus` or `use` multiple times to use different focal values:
 
```js
//rows with truthy in pass column and >50 in points column
x.rowQ('pass').sift().focus('points').sift(v => v > 50).do();

//rows with truthy in pass column, ordered by values in points column
x.rowQ('pass').sift().focus('points').order().do();
```

`use` can be used for focal values that depend on multiple columns:

```js
//rows that sum to >100
x.rowQ().use(x.sum(1)).sift(s => s > 100).do();
```

---

##### `sift`

The `sift` modifier filters rows. The argument specifies how focal values (and hence the rows) are filtered:

* no argument or `undefined`: truthy focal value

* non-array: focal value equal to (`===`) to argument

* array: focal value equal to any entry of the argument

* function: focal value, (original) row index/key and calling array passed to function; row retained if function returns truthy

Examples:

```js
//rows with a truthy value in the points column
x.rowQ('points').sift().do();

//select rows with 50 in the points column
x.rowQ('points').sift(50).do();

//select rows with 50, 60 or 70 in the points column
x.rowQ('points').sift([50,60,70]).do();

//select rows with less than 50 in the points column
x.rowQ('points').sift(p => p < 50).do();
```

---

##### `unique`

The `unique` modifier removes duplicate focal values &mdash; only rows corresponding to the first appearance of each unique focal value are retained. Focal values are compared using the same algorithm as [[set theory methods|Set-Theory]] use when comparing elements.

Example:

```js
//rows with first appearance of each unique value in rank column
x.rowQ('rank').unique().do();
```

---

##### `order`

`rowQ` preserves row order by default. Use the `order` modifier to change this. The argument of `order` specifies how the focal values (and hence the rows) are ordered. The argument of `order` can be a string or a function &mdash; see [[order|basic#method_order]].

Examples:

```js
//order on points column, 'number-asc' used by default
x.rowQ('points').order().do();

//order on grade column, descending
x.rowQ('grade').order('string-desc').do();
```

---

##### `top`

The `top` modifier specifies the maximum number of rows to return:

```js
// up to first 10 rows with a truthy value in the pass column
x.rowQ('pass').top(10).do();
```

---

##### `row`, `col`, `page`

By default, the result of a `rowQ` query includes all of the columns and pages of the original array. To include only specific columns and pages, pass their indices/keys to the `col` and `page` modifiers respectively.

The position of these modifiers within the query is *not* important. Since they only affect the query when it is being resolved, they are normally called immediately prior to `do`.

Examples:

```js
//rows with truthy in pass column; return points column 
x.rowQ('pass').sift().col('points').do();

//rows with truthy in pass column; return points and grade columns
x.rowQ('pass').sift().col(['points','grade']).do();
```

---

##### `return`
The `return` modifier specifies what to return. If not used (or called with no argument or `undefined`) a query returns a subcube of the original array &mdash; the filtered rows and the specified columns and pages. Call `return` with `'posn'` or `'count'` to modify this behavior:

```js
//rows with a truthy value in the pass column
x.rowQ('pass').sift().do();

//row indices/keys of selected rows
x.rowQ('pass').sift().return('posn').do();

//count rows with a truthy value in the pass column
x.rowQ('pass').sift().return('count').do(); 
```

---