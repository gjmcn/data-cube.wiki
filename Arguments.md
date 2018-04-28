Arguments of DataCube methods are treated as follows:

* An array/cube argument is 'unpacked' into a list of values referred to as **singletons**. The shape, keys and labels of an argument are ignored.

* A non-array is a singleton. Since array arguments are unpacked into singletons, a 1-entry array is also a singleton. For example,  `7` and `[7]` are equivalent singletons, as are `{a:5, b:6}` and `[{a:5, b:6}]`.

An example:

```js
let x = [10,2].cube();         //10-by-2, all entries undefined
let y = [1,4,7,8].$shape(2);   //2-by-2

x.row(3);     //get row 3
x.row([3]);   //get row 3
x.row(y)      //get rows 1, 4, 7 and 8 (shape of y ignored)

x.$row(3,50);        //set each entry of row 3 to 50 (50 is broadcast, see below)
x.$row([5,6],y);     //set entries of rows 5 and 6 to 1, 4, 7, 8
x.$row([5,6],[y]);   //set each entry of rows 5 and 6 to the matrix y
```

Note that on the final line above, `[y]` is unwrapped to the singleton (in this case a matrix) `y`. I.e. for a method to see an array as a singleton, the array must be wrapped in an additional array.

The behavior described above applies to most methods. There are cases where an array argument is automatically treated as a singleton rather than a list of values &mdash; and where the shape, keys and labels of the argument are important. These cases are normally intuitive. For example, when joining two tables with [[merge|Query#method_merge]] or when using the [data-cube-linear-algebra](https://github.com/gjmcn/data-cube-linear-algebra) package.

## Corresponding Entries
Many methods combine each entry of the original array with the corresponding entry of an argument (or arguments). When this is the case, the argument must be a singleton (see broadcasting below) or have the same number of entries as the original array. Recall that (unless stated otherwise in a method's documentation) the shape of an argument is not important:

```js
let v = [3,4];
let rv = [5,6].$shape(1);   //'row vector' (1-by-2)
v.add(rv);                  //-> [8,10]
```

## Broadcasting
Where appropriate, methods **broadcast** singletons to match the original array and/or other arguments. Singletons are not copied during broadcasting; the same argument is used repeatedly.

A simple example:

```js
let x = [5,6,7];
x.row([0,2],8);   //-> [8,6,8], 8 is broadcast
```

Here is a more complex example; `method` broadcasts its second and third arguments:

```js
let s = ['abcd','vwxyz'];
s.method('substr', 1, 2);           //-> ['bc','wx']
s.method('substr', [1], [2]);       //-> ['bc','wx']
s.method('substr', [1,2], 3);       //-> ['bcd','xyz']
s.method('substr', 1, [2,3]);       //-> ['bc','wxy']
s.method('substr', [1,2], [2,3]);   //-> ['bc','xyz'], no broadcasting required
```

Many methods broadcast one or more arguments; [[operator-like methods|Entrywise#method_op_like]] also broadcast the original array:

```js
[3,4].add(5);     //-> [8,9], 5 is broadcast
[3].add([4,5]);   //-> [7,8], 3 is broadcast
```

Except for [[concatenation|Basic#method_concatenate]], DataCube only broadcasts singletons. Use `to` in other cases:

```js
let v = [3,4];
let m = [5,6,7,8].$shape(2);   //2-by-2
v.add(m);                      //error: shape mismatch
v.to(m).add(m)                 //add v to each column of m
```