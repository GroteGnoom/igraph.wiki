Any external libraries used by igraph must satisfy the following requirements:

 - They must not print to the terminal.
 - They must not terminate the program when an expected error occurs (must not call `abort()`). Instead, it should be possible to hook up igraph's error handling mechanism.
 - If they use random numbers, it should be possible to hook up igraph's own random number generator.
 - If the functions provided by the library may take a very long time (e.g. they have exponential complexity), they should have interruption support.

