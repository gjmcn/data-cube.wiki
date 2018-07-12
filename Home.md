# Introduction

Data-Cube manipulates JavaScript's native arrays so that an array behaves both as a normal array and as a *cube*: a 3-dimensional array whose entries and *subcubes* can be accessed using integer indices or keys (which can be anything). Cubes make it easy to handle data that naturally fit into a multidimensional array or a 'data-table'. Since Data-Cube manipulates the native array class, the syntax for using cubes is clean and simple, e.g.

```js
[3,4].cube(1);         //3-by-4 matrix, each entry is 1
[5,6,7,8].$shape(2);   //change shape of array to 2-by-2 ($ indicates a setter)
```

Some notes:

* Formally, a cube always has 3 dimensions: rows, columns and pages. However, the following names are useful:
	* matrix: cube with 1 page
	* vector: cube with 1 column and 1 page

* The first argument of many cube methods is the dimension to operate on. Dimensions are referred to by number:
	* `0`: rows/down
	* `1`: columns/across
	* `2`: pages/back

* There are lots of cube methods, e.g.
	* get/set entries and subcubes: `at`, `row`, ...
	* operators: `add`, `and`, ...
	* reduce: `sum`, `maxPosn`, ...
	* query: `rowQ`, `colQ`, `pageQ`
	* set theory: `union`, `inter`, `diff`, ...

* Cube methods behave sensibly when passed arrays or non-arrays. E.g. `lt` is the less-than method:
	```js
	[3,6].lt(5);       //-> [true, false]
	[3,6].lt([5,9]);   //-> [true, true]
	```

* Setters return the modified cube which allows chaining, e.g. `x.$shape(y).$key(z)`. 

* Standard arrays behave as normal. Once a cube method is called on an array, it behaves _almost_ as normal &mdash; the following restrictions apply:
	* native methods mutate the calling array (e.g. `push` and `pop`) throw an error
	* the length of a cube _cannot_ be changed

* There are plugins that add additional cube methods, e.g.
	* [data-cube-html](https://github.com/gjmcn/data-cube-html) for DOM manipulation
	* [data-cube-print-html](https://github.com/gjmcn/data-cube-print-html) for printing cubes in HTML documents