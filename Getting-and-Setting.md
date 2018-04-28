Each setter method has the same name as the corresponding getter, but prefixed with `$` &mdash; e.g. `row` is a getter, `$row` is the corresponding setter.

Setters return the modified cube; this allows setters to be chained.

A setter takes the same arguments as the corresponding getter, plus one additional argument: the new value(s) for the thing being set. A setter uses the last argument passed as the new value; this allows getter arguments to be omitted:

```js
let x = [3,4].rand();   //3-by-4, random numbers
x.$at(1,2,0,7);         //set entry at row 1, column 2, page 0 to 7
x.$at(1,2,7);           //same, use default (0) for 3rd argument
```

Notes:

* For getters/setters that have `0` as a default index, the first row/col/page is used by default even when the corresponding dimension has keys. Similarly, if `-1` is the default, the last row/col/page is used.
Passing `0` or `-1` explicitly for dimensions that have keys will not produce this behavior &mdash; `0` and `-1` will be used as keys.

* Subcube and entry setters do not change keys or labels.