## Indices and Keys
Rows, columns and pages are referred to by their (integer) index by default. Negative indices count back from the end of the relevant dimension.

If a dimension is given keys, these are used instead of indices (though [[square brackets|Getters-and-Setters#square_brackets]] always use indices).

Boolean indices can also be used where appropriate &mdash; regardless of whether or not a dimension has keys.

Notes:

* A key can be anything (string, number, function, object etc.) except `undefined`, `null`, `true` or `false`. The reasons for the restrictions:

    * keys are frequently passed as arguments, but most methods interpret `undefined` as an omitted argument (and use a default value if appropriate)
    
    * `null` can be passed instead of indices/keys to many methods to indicate that all indices/keys of a dimension should be used

    * `true` and `false` are interpreted as Boolean indices by methods that can use these

* Keys on the same dimension must be unique (internally, they are the keys of a [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)).

* Integers can be used as keys, but will no longer behave as indices. For example, if `2` is used as a row key, it need not correspond to the third row. Similarly, `-2` could be used, but need not correspond to the penulitimate row.

* Unless otherwise stated, methods throw an error if passed an unused index or key.

* When multiple indices/keys are passed in an array (e.g. `x.row([2,4,9])`), the shape of the array is unimportant.

* Many methods can be passed a single key or multiple keys in an array. With these methods, be careful when using arrays as keys (which is rare in practice):

  ```js
  let k = ['a','b'];
  x.row('a');       //-> row with key 'a'
  x.row(k);         //-> rows with keys 'a' and 'b'
  x.row([k]);       //-> row with key k
  x.row([k,'c']);   //-> rows with keys k and 'c'  
  ``` 

* Use [[remove|Getters-and-Setters#method_remove]] to remove keys and revert to using indices.

## Labels
Each dimension can have a string label. Labels are useful for keeping track of what each dimension represents and also, for printing and plotting cubes. However, labels are not used to the same extent that keys are. Whereas keys replace indices, labels *do not* replace dimension numbers &mdash; i.e. methods will not accept a dimension's label instead of its number.