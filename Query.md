---

<a name="method_query" href="#method_query">#</a><br>
**rowQ:** `Array.prototype.rowQ(col = null, page = null)`&emsp;<sup><b>[added &#10799;&emsp;tests &#10799;]</b></sup><br>
**colQ:** `Array.prototype.colQ(row = null, page = null)`<br>
**pageQ:** `Array.prototype.pageQ(row = null, col = null)`

**For simplicity, this section describes `rowQ`; the behavior generalizes to `colQ` and `pageQ` intuitively.**

A query has the following steps:

* call `rowQ` to creates a _query object_

* call *modifiers* to modify the query

* call a *terminator* to end the query and return the result.

Modifiers and terminators are methods of the query object.

The arguments of `rowQ` are discussed with the [[focus|Query#query_method_focus]] modifier.

The modifiers and terminators are summarized below and discussed in detail in the following sections.

**Modifiers**

Name | Description | Default behavior| 
|:--|:--|:--|
`focus` | focal column and page | first column and page
`use` | explicit focal values | 
`sift` | filter focal values | filter on truthy/falsy
`unique` | unique focal values
`order` | order focal values | assume strings, ascending
`top` | limit number of focal values | 

**Terminators**

Name | Returns | Default behavior| 
|:--|:--|:--|
`count` | number of rows | 
`posn` | row indices/keys |
`ret` | subcube of original array | all columns and pages 

**Notes**

* The order in which modifiers are called *is* important &mdash; the modifiers are applied in this order.

* The same modifier can be used multiple times.

* As usual, a non-array argument is equivalent to a 1-entry array. Arguments are not broadcast.

* Queries are not used for grouping; use [[group|Basic#method_group]].

---

### Modifiers

---

##### <a name="query_method_focus" href="#query_method_focus">#</a> `focus`, `use`
During a query, each row is represented by a **focal value**. The focal values can be:

* The vector associated with a given column and page of the original array. These are specified using the `focus` method; the first argument is a column index/key, the second is the page index/key. Omit an argument (or pass `null` or `undefined`) to use the first column/page.

* Set explicitly with the `use` modifier. There must be the same number of focal values as the original array has rows.

If neither of `focus` or `use` is called, the entries in the first column and first page are used. A useful consequence of this default behavior is that neither `col` nor `page` need be used with vectors and `page` need not be used with matrices.

All decisions about a row (such as whether to keep it or whether it appears before or after another row when ordering) are based on its focal value. Hence, we use terms such as 'filter rows' and 'filter focal values' interchangeably.

`rowQ` calls `focus` automatically:

```js
//rows with truthy value in pass column (first page)
x.rowQ('pass').sift().ret();

//same
x.rowQ.focus('pass').sift().ret();
```

The focal values can be changed during a query:
 
```js
//rows with truthy in pass column and >50 in points column
x.rowQ('pass').sift().focus('points').sift(v => v > 50).ret();

//rows with truthy in pass column, ordered by values in points column
x.rowQ('pass').sift().focus('points').order().ret();
```

The following example uses focal values that depend on multiple columns:

```js
//rows that sum to >100
x.rowQ().use(x.sum(1)).sift(s => s > 100).ret();
```

---

##### <a name="query_method_sift" href="#query_method_sift">#</a> `sift`

Filter focal values based on the passed argument:

* no argument or `undefined`: retain truthy focal values

* non-array: retain focal values equal to (`===`) to argument

* array: retain focal values equal to any entry of the argument

* function: called on each focal value; the focal value, row index/key and original array is passed to the function; the focal value is retained if the function returns truthy

Examples:

```js
//rows with a truthy value in the points column
x.rowQ('points').sift().ret();

//rows with 50 in the points column
x.rowQ('points').sift(50).ret();

//rows with 'A' or 'E' in the grade column
x.rowQ('grade').sift(['A','E']).ret();

//rows with less than 50 in the points column
x.rowQ('points').sift(p => p < 50).ret();
```

---

##### <a name="query_method_unique" href="#query_method_unique">#</a> `unique`

The `unique` modifier removes duplicate focal values &mdash; the first appearance of each unique focal value is retained. Focal values are compared using the same algorithm as [[set theory methods|Set-Theory]] use when comparing elements.

Example:

```js
//rows with first appearance of each unique value in grade column
x.rowQ('grade').unique().ret();
```

---

##### <a name="query_method_order" href="#query_method_order">#</a> `order`

Row order is preserved by default, but this can be changed using the `order` modifier. The argument of `order` specifies how the focal values are ordered. The argument can be a string or a function &mdash; see the DataCube array method [[order|basic#method_order]].

Examples:

```js
//order on points column, 'number-asc' used by default
x.rowQ('points').order().ret();

//order on grade column, descending
x.rowQ('grade').order('string-desc').ret();
```

---

##### <a name="query_method_top" href="#query_method_top">#</a> `top`

The `top` modifier limits the number of focal values:

```js
//up to first 10 rows with a truthy value in the pass column
x.rowQ('pass').top(10).ret();
```

---

### Terminators

---

##### <a name="query_method_count" href="#query_method_count">#</a> `count`

Returns the number of rows that satisfy the query.

Example:

```js
//number of rows with a truthy value in the pass column
x.rowQ('pass').sift().count();
```

---

##### <a name="query_method_posn" href="#query_method_posn">#</a> `posn`

Returns an array containing the indices/keys of the rows that satisfy the query.

Example:

```js
//indices/keys of rows with a truthy value in the pass column
x.rowQ('pass').sift().posn();
```

---

##### <a name="query_method_ret" href="#query_method_ret">#</a> `ret`

Returns a subcube of the original array &mdash; the rows that satisfy the query. The first argument of `ret` is the indices/keys of the columns to include in the subcube. All columns are included if the argument is omitted (or if `null` or `undefined` is passed). Similarly, the second argument of `ret` is the indices/keys of the pages to include in the returned subcube.

Examples:

```js
//rows with truthy in pass column; return points column 
x.rowQ('pass').sift().ret('points');

//rows with truthy in pass column; return points and grade columns
x.rowQ('pass').sift().ret(['points','grade']);
```

---