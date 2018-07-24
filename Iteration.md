To iterate over entries, use standard approaches such as `for` and `for...of` loops and the native array methods `forEach` and `map`. Also see the cube method [[cmap|Entrywise#method_cmap]].

There are currently no generators or methods for iterating over a dimension. For now, use [[ind|]], [[key|]] or [[indKey|]] and loop over the indices or keys. For example, to loop over rows and get the corresponding subcube at each step:

```js
//always works
for (let j of x.indOrKey()) x.col(j);

//loop over keys
for (let j of x.key()) x.col(j);

//loop over indices
for (let j of x.ind()) x.col(j);

//loop over indices, for loop
for (let j=0; j<x.n()-1; j++) x.col(j);
``` 



