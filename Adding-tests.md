# Adding a test to igraph

## Step 1: always work in de `develop` branch

## Step 2: add the test

There are two kinds of basic tests in igraph: 
1. examples which have their output checked
2. unit tests

Examples are located in `examples/simple`. To add a test here:
* add a simple, short and educational example
* add its expected out put as a .out file

Unit tests are in `tests/unit`. To add a test here:
* add a test to an existing file, or create a new one. The test should return 0 if it passes, some other int when it fails. 
* you can also print output and check it with a .out file.

Copyright notices should look like the one [here](https://raw.githubusercontent.com/igraph/igraph/4a4ca7fafd8a934607ec433446b896d8278a5fe3/tests/unit/igraph_st_mincut_value.c).

## Step 3: make sure the test is included in the list of tests

After adding the test itself, add the test name to tests/CMakeLists.txt

## Step 4: check the test

Go to your build directory and use 
```cmake --build . --target check```
to check the tests. Check if it fails on the wrong outputs or assertions, and if it passes if everything is correct.