### About igraph

Igraph is a software package and platform for graph algorithms, both classic and recent. It is written in C (with some C++ libraries included), and has interfaces from R and Python. This allows users quick prototyping in a high level language, and also efficient implementations in C/C++. 

Its main focus is efficient handling of sparse graphs, that fit into the memory. It implements algorithms to generate various random graphs, calculate shortest paths, cliques, vertex centrality indices, maximum flows, community structure, and a lot more.

It is widely used in research, currently about 150 R packages depend on the igraph R package, and it was cited in more than 700 scientific papers. In a non-representative survey it was the top 56th downloaded R package.

igraph development takes place on github: https://github.com/igraph/igraph. 

### Project ideas

#### Julia interface for igraph

##### Brief explanation

Julia is a new modern, high level, dynamic programming language, under heavy development (See http://julialang.org/). The proposed project is about writing a Julia-igraph wrapper, so that it is possible to call igraph functions from Julia.

There are two main benefits of the project. One is providing a huge set of algorithms for Julia users. The second one is essentially stress-testing Julia; igraph might be the largest Julia package yet, and its integration into Julia will likely point out design glitches, or simply bugs in Julia.

#### Expected results

A fully functional Julia-igraph interface, potentially auto-generated using a wrapper generator.

#### Used technologies

C, Julia, potentially Python (for auto-generating the wrapper), since Julia is not widespread (yet), its knowledge is not required from the student. 

#### Mentor

Gabor Csardi, with help from Julia developers

### Web-based graph editor



### Parallel graph algorithms using OpenMP

