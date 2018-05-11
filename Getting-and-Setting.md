Each setter method has the same name as the corresponding getter, but prefixed with `$` &mdash; e.g. `row` is a getter, `$row` is the corresponding setter.

Setters return the modified cube; this allows setters to be chained.

A setter takes the same arguments as the corresponding getter, plus one additional argument: the new value(s) for the thing being set. All setters use the last argument passed as the new value; this allows getter arguments to be omitted:

```js
let x = [5,4,3].rand();     //5-by-4-by-3
x.$sc([0,4], 2, null, 9);   //set subcube entries to 9 (rows 0 and 4, col 2, all pages)
x.$sc([0,4], 2, 9);         //same, use default null to indicate 'all pages'
```

In some cases, `null` behaves as `undefined` &mdash; i.e. it indicates that the default argument value should be used. In particular, `null` is used with getters and setters when the default is not a simple value. This is demonstrated in the example above where `null` indicates 'all pages'. Here is another example:

```js
let x = [5,2].rand().$key(['a','b','c','d','e']);   //5-by-2 with row keys
x.down(null,'c');   //rows from null to 'c'; null indicates 'first row'
```

Notes:



* Subcube and entry setters do not change keys or labels.

