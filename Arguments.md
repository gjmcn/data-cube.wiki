Arguments of cube methods are treated as follows:

* An array/cube argument is simply a list of values &mdash; the shape, keys and labels are ignored.

* A non-array argument and a 1-entry array argument are equivalent; they are both **singletons**. For example, `7` and `[7]` are equivalent arguments.

An example:

```js
let x = [10,2].cube();         //10-by-2, all entries undefined
let y = [1,3,5,7].$shape(2);   //2-by-2

x.row(2);     //get row 2
x.row([2]);   //get row 2
x.row(y)      //get rows 1, 3, 5 and 7 (shape of y ignored)

x.$row(2,50);         //set each entry of row 2 to 50 (50 is broadcast, see below)
x.$row([4,6], y);     //set entries of rows 4 and 6 to 1, 3, 5, 7
x.$row([4,6], [y]);   //set each entry of rows 4 and 6 to the matrix y
```

The behavior described above applies to most methods. There are cases where an array/cube argument is treated as a 'whole' rather than as a list of values &mdash; and where the shape, keys and labels of the argument are significant. For example, see the [[operator-like |Entrywise#method_op_like]] and [[concatenation|Concatenate-and-Repeat#method_concatenate]] methods.

## Defaults

Many arguments have default values that are used when the argument is omitted or `undefined` (or `[undefined]`). In many cases, the default value `null` is used to to indicate a 'default behavior' rather than a fixed default value. For example:

```js
//rows 3 and 4, all columns, page 'b'
x.subcube([3,4], null, 'b');
```

Note that `null` is just a default value and passing `undefined` or omitting the argument will result in the same behavior.

## Broadcasting
Where appropriate, methods **broadcast** singletons. Singletons are not copied during broadcasting; the same argument is used repeatedly.

A simple example:

```js
let x = [5,6,7];
x.$row([0,2], 8);   //set rows 0 and 2 to 8 (8 is broadcast)
```

Here is a more complex example; `method` broadcasts all of its arguments:

```js
let s = ['abcd','vwxyz'];
s.method('substr', 1, 2);             //-> ['bc', 'wx']
s.method('substr', [1], [2]);         //-> ['bc', 'wx']
s.method('substr', [1,2], 3);         //-> ['bcd', 'xyz']
s.method('substr', 1, [2,3]);         //-> ['bc', 'wxy']
s.method('substr', [1,2], [2,3]);     //-> ['bc', 'xyz']
s.method(['substr','slice'], 1, 3);   //-> ['bcd', 'wx']
```

Many methods broadcast one or more arguments; [[operator-like |Entrywise#method_op_like]] methods also broadcast the calling array:

```js
[3,4].add(5);     //-> [8, 9], 5 is broadcast
[3].add([4,5]);   //-> [7, 8], 3 is broadcast
```

Only singletons are broadcast. Use `to` in other cases:

```js
let v = [3,4];
let m = [5,6,7,8].$shape(2);   //2-by-2
v.add(m);                      //error: shape mismatch
v.to(m).add(m)                 //add v to each column of m
```

