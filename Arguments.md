Arguments of cube methods are typically treated as follows:

* An array argument is simply a list of values &mdash; the shape, keys and labels are ignored.

* A non-array argument and a 1-entry array argument are equivalent; they are both **singletons**. For example, `7` and `[7]` are equivalent arguments.

An example:

```js
let x = [10,2].rand();         //10-by-2, random entries
let y = [1,3,5,7].$shape(2);   //2-by-2

x.row(2);     //get row 2
x.row([2]);   //get row 2
x.row(y);     //get rows 1, 3, 5 and 7 (shape of y ignored)

x.$row(2, 50);      //set each entry of row 2 to 50 (50 is broadcast, see below)
x.$row([4,6], y);   //set entries of rows 4 and 6 to 1, 3, 5, 7
```

The behavior described above applies to most methods, but there are cases where the shape, keys and labels of an argument are significant. For example, see the [[operator-like |Entrywise#method_op_like]] and [[concatenation|Concatenate-and-Repeat#method_concatenate]] methods.

## Defaults

Many arguments have a default value that is used when the argument is omitted or `undefined`. In many cases, the default value `null` is used to to indicate a 'default behavior' rather than a fixed default value. For example:

```js
//rows 3 and 4, all columns, page 'b'
x.subcube([3,4], null, 'b');
```

## Broadcasting
Where appropriate, methods **broadcast** singletons. Singletons are not copied during broadcasting; the same argument is used repeatedly.

A simple example:

```js
let x = [3,4].rand();   //3-by-4, random entries
x.$row([0,2], 8);       //set rows 0 and 2 to 8 (8 is broadcast)
```

Another example; `method` broadcasts all of its arguments except the first:

```js
let s = ['abcd','vwxyz'];
s.method('slice', 1, 3);           //-> ['bc', 'wx']
s.method('slice', 1, [3,4]);       //-> ['bc', 'wxy']
s.method('slice', [1,2], 3);       //-> ['bc', 'x']
s.method('slice', [1,2], [3,4]);   //-> ['bc', 'xy']
```

[[Operator-like|Entrywise#method_op_like]] methods are special since they also broadcast the calling array:

```js
[3,4].add(5);     //-> [8, 9], 5 is broadcast
[3].add([4,5]);   //-> [7, 8], 3 is broadcast
```

Only singletons are broadcast. Use [[tile|Concatenate-and-Repeat#method_tile]] or [[tileTo|Concatenate-and-Repeat#method_tile_to]] in other cases.
