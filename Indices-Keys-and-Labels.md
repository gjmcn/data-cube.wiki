## Indices and Keys

Rows, columns and pages can be referred to by their index or their key (if the given dimension has been given keys). Most methods can be passed indices or keys; the following rules apply:

* A number is treated as an index; anything else is treated as a string key.

* An index must be an integer. Negative integers count back from the end of the relevant dimension.

* Unless otherwise stated, methods throw an error if passed an unused index or key.

**Important:** some methods do not follow these rules. See the documentation on individual methods for details.

Other notes on indices and keys:

* When multiple indices/keys are passed in an array (e.g. `x.row([2,4,9])`), the shape of the array is unimportant.

* Since indices are numbers and keys are strings, a key can be e.g. `'2'` and need not correspond to the index `2`.

* Keys on the same dimension must be unique (after conversion to strings).

* Keys are not tied to indices. For example, if the rows of a cube are reordered, the row keys are reordered likewise.

* The strings `'undefined'` and `'null'` are valid keys. However, passing `undefined` or `null` as a key to methods may not have the desired effect. In particular, many methods:

    * have a default value for an index/key that is used if an argument is omitted or is `undefined`.

    * use `null` to indicate that all indices of a dimension should be used 

  To avoid confusion, pass the strings `'undefined'` and `'null'` when using them as keys.

## Labels

Each dimension can have a string label. Labels are useful for keeping track of what each dimension represents and also, when printing or plotting arrays. However, labels are not used to the same extent that keys are. Whereas (many) methods will accept keys instead of indices, methods will not accept a dimension's label instead of its number.