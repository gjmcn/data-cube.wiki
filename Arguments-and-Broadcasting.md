## Arguments
Many methods combine each entry of the original array with the corresponding entry of an argument (or arguments). When this is the case, the argument must be a singleton (see below) or have the same number of entries as the original array. Unless stated otherwise in a method's documentation, the shape of the argument is not important:

```js
let v = [3,4];              //-> vector
let rv = [5,6].$shape(1);   //-> 'row vector'
v.add(rv);                  //-> [8,10], vector
```

## Broadcasting
Broadcasting means that singleton arguments (1-entry arrays or non-arrays) are automatically 'stretched' to match the original array and/or other arguments. Singletons are not copied during broadcasting &mdash; the same argument is used repeatedly.

As an example, `method` broadcasts its second and third arguments:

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

Also, when passed a truthy second argument, operator-like methods return an array with the shape, keys and labels of the first argument.

Except for [[concatenation|Basic#method_concatenate]], DataCube only broadcasts singletons. Use `to` in other cases:

```js
let v = [3,4];                 //vector
let m = [5,6,7,8].$shape(2);   //2-by-2 matrix
v.add(m);                      //-> error: shape mismatch
v.to(m).add(m)                 //add v to each column of m
```
