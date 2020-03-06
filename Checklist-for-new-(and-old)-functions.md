**Go through this checklist when implementing new functions for igraph.**

### Basics

 - Did you use `IGRAPH_CHECK` where necessary?

 - Did you make the function interruptible?

 - Did you make sure that all allocated memory is freed even if the function is interrupted? (See `IGRAPH_FINALLY`)

 - Did you include the function definition in `functions.def`? This file is needed to build the R interface.

### Check the input for validity

 - Did you think about whether this algorithm (or its implementation) works with undirected/directed graphs? Graphs with self-loops? Graphs with multi-edges?

 - If the function ignores edge directions, but does not work with multigraphs, did you consider that a directed graph with reciprocal edges (`1->2`, `2->1`) is effectively treated as a multigraph?

 - If the input is a graph: Did you check edge cases, such as the null graph, singleton graph, etc.? Special cases such as complete graphs, disconnected graphs, etc.?

 - If the algorithm works with weighted graphs, does it require non-negative or strictly positive weights? Does the program check the weight vector for validity (including length)?

### For implementations that use C++

 - Make sure to catch any exceptions and translate them to igraph error codes. No exception should escape an `extern "C"` function. Remember that C++ standard library functions may throw exceptions too (e.g. out of memory).

### When integrating a library

 - Some libraries print debugging output to the console using `printf`/`fprintf`. Make sure this printing is disabled.

### Documentation

 - Remember to document what is valid input (see _Check input for validity_ section above).

 - When adding references, make sure to use a DOI-based permalink. Such links are guaranteed not to break.

 - When appropriate, mention reasonable default parameter values, as a guide to the maintainers of the high-level interfaces.

### Changelog

 - After merging a new feature or a breaking change, immediately add a note in [CHANGELOG.md](https://github.com/igraph/igraph/blob/master/CHANGELOG.md) under the [Unreleased] heading.