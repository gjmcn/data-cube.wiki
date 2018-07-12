We are currently focused on the design and initial implementation of Data-Cube. Once all the core methods are added, we will work on improving performance.

### Tips

* `at` and `$at` are slow. Use square brackets or vectorized code instead.

* When concatenating multiple arrays/values, use a single call to `v`, `h` or `d`. For example, `a.h(b,c,d)` is fater than `a.h(b).h(c).h(d)`.

* Various methods have an argument that controls the type of subcube used/returned. The `'core'` and `'array'` options are faster than the default `'full'`. 

* Do not call `key` inside loops &mdash; `key` constructs a new array of keys from a map each time it is called. Instead, loop over keys with e.g. `rows` or call `key` once and assign the result to a variable.
