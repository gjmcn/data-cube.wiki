## Short Term 

**Technical**
* Finish adding tests.
* Tests for plugins.
* Automate testing over different browsers?
* Import/export methods.
* Linear algebra methods.
* New plugins by wrapping existing libraries to make them array-oriented. In particular:
  * maths and stats functions; consider stdlib, Math.js, jStat and simple-statistics
  * d3 modules such as d3-scale, d3-interpolate, d3-ease, d3-format, d3-color
* Extend data-cube-html module. Current methods greatly simplify basic DOM manipulation, but consider if need advanced, opinionated concepts such as D3's grouped selections, the enter-update-exit approach and joins?
* Benchmarking and identifying performance issues
* Methods that change number of entries:
  * `$put`: cube version of `push`; 
  * `$cut`: cube version of `splice`; call as `x.$cut(dim, start, end, ret, val)`; where `val` is the optional repacement subcube (which need not have the same length as the subcube being removed on dimension `dim`)
    
  These methods should use the same rules as concatenation methods for handling shape and keys &mdash; so unlike e.g. `down`, `$cut` will not broadcast `val`. 

* print recursively - data-cube-print-html
* nteract and hydrogen



**Documentation and Tutorials**
* Example(s) with every method.
* More Obervable notebook demos/tutorials.

## Longer Term

**Technical**
* Machine learning plugin.
* gpu.js plugin for linear algebra methods.
* data tables
* data-cube plotting - from scratch or tighter bindings so user not required to transform data explicitly




 