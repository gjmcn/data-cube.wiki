## Indices and Keys
Rows, columns and pages are referred to by their (integer) index by default. Negative indices count back from the end of the relevant dimension.

If a dimension is given keys, these are used instead of indices (though [[square brackets|Get-and-Set-Entries#square_brackets]] always use indices).

Notes:

* A key can be anything (string, number, function, object etc.) except `undefined` or `null`.

* Keys on the same dimension must be unique (internally, they are the keys of a [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)).

* Integers can be used as keys, but will no longer behave as indices. For example, if `2` is used as a row key, it need not correspond to the third row. Similarly, `-2` could be used, but need not correspond to the penulitimate row.

* Unless otherwise stated, methods throw an error if passed an unused index or key.

* Indices are numbers:
  ```js
  let x = [5,2].rand();   //-> 5-by-2, random entries
  x.row(3);               //-> 1-by-2, row 3 of x
  x.row('3');             //error 
  ```

## Labels
Each dimension can have a (non-empty) string label. Labels are useful for keeping track of what each dimension represents and also, for printing and plotting cubes. However, labels are not used to the same extent that keys are. Whereas keys replace indices, labels *do not* replace dimension numbers &mdash; i.e. methods will _not_ accept a dimension's label instead of its number.