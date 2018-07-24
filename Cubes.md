## Dimensions
Formally, a cube always has 3 dimensions: **rows**, **columns** and **pages**. However, the following names are useful:

* **matrix**: cube with 1 page
* **vector**: cube with 1 column and 1 page

The dimensions of a cube are numbered:

* 0: rows
* 1: columns
* 2: pages

## Indices and Keys
Rows, columns and pages are referred to by their (integer) **index** by default. Negative indices count back from the end of the relevant dimension.

If a dimension is given **keys**, these are used instead of indices (though square brackets behave as normal so willl always use 'vector indices').

Notes:

* A key can be anything (string, number, function, object etc.) except `undefined` or `null`.

* Keys on the same dimension must be unique (internally, they are the keys of a [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)).

* Integers can be used as keys, but will no longer behave as indices. For example, if `2` is used as a row key, it need not correspond to the third row. Similarly, `-2` could be used, but need not correspond to the penulitimate row.

* Unless otherwise stated, methods throw an error if passed an unused index or key.

## Labels
Each dimension can have a (non-empty) string label. Labels are useful for keeping track of what each dimension represents and also, for printing and plotting cubes. However, labels are not used to the same extent that keys are. Whereas keys replace indices, labels *do not* replace dimension numbers &mdash; i.e. methods will _not_ accept a dimension's label instead of its number.

## Notes
* Methods that **mutate** an array (i.e. change its entries, shape, keys or labels) have names that start with `$`. Most of these methods are **setters** that correspond to **getters** of the same name (but without the `$`). For example, `$row` sets rows, `row` gets rows, .

* Indices, dimensions and dimension lengths are numbers &mdash; methods will throw an error if passed non-numbers.

* As usual with JavaScript, indices are zero-based (i.e. indices start at 0).

* Rather than using row, column and page indices (or keys), some methods use a **vector index**: a single linear index that counts from the first entry to the last ignoring the cube's shape. In this case, negative indices count back from the last entry. (Note that square brackets can be used to get/set entries as normal. Square brackets use vector indices, but negative values cannot be used and no error is thrown if an entry does not exist). 

