### About igraph

Igraph is a software package and platform for graph algorithms, both classic and recent. It is written in C (with some C++ libraries included), and has interfaces from GNU R (http://www.r-project.org) and Python. This allows users quick prototyping in a high level language, and also efficient implementations in C/C++. 

Its main focus is efficient handling of sparse graphs, that fit into the memory. It implements algorithms to generate various random graphs, calculate shortest paths, cliques, vertex centrality indices, maximum flows, community structure, and a lot more.

It is widely used in research, currently about 150 R packages depend on the igraph R package, and it was cited in more than 700 scientific papers. In a non-representative survey it was the top 56th downloaded R package.

igraph development takes place on github: https://github.com/igraph/igraph. 

### Project ideas

#### 1 Julia interface for igraph

##### Brief explanation

Julia is a new modern, high level, dynamic programming language, under heavy development (See http://julialang.org/). The proposed project is about writing a Julia-igraph wrapper, so that it is possible to call igraph functions from Julia.

There are two main benefits of the project. One is providing a huge set of algorithms for Julia users. The second one is essentially stress-testing Julia; igraph might be the largest Julia package yet, and its integration into Julia will likely point out design glitches, or simply bugs in Julia.

#### Expected results

A fully functional Julia-igraph interface, potentially auto-generated using a wrapper generator.

#### Used technologies

C, Julia, potentially Python (for auto-generating the wrapper), since Julia is not widespread (yet), its knowledge is not required from the student. 

#### Mentor

Gabor Csardi, with help from Julia developers

### 2 Web-based graph editor

While the R/Python igraph interfaces support graph drawing, this drawings are static, and no interactive graph editing is possible currently (apart from a very basic editor in Tcl/Tk, which turned out to be a dead end). This project is about implementing a web-based graph editor, that is platform independent, and can be used in a standalone mode or connected to an R or Python process, through websockets.

#### Expected results

A functional graph editor that can be used in standalone mode, or connected to an R or Python process. Support for controlling the editor in the igraph R and/or Python packages.

#### Used technologies

JavaScript or CoffeeScript, probably d3.js, R and/or Python, websockets.

#### Mentor

Gabor Csardi and/or Tamas Nepusz depending on whether the R or Python connection (or both) will be implemented.

### 3 Parallel graph algorithms using OpenMP

igraph is one of the fastest piece of software for graph algorithms. It is, however, sequential, uses no parallelism. The proposed project is modifying a selected set of algorithms, already implemented in igraph, and creating their parallel version using OpenMP. OpenMP can be used in the R and Python interfaces as well, so not only the C/C++ core library would benefit from this.

There are many super linear algorithms (linear algorithms are probably not worth to perform in parallel) in igraph that can be parallelized relatively easily with OpenMP, e.g. betweenness and closeness centrality scores, transitivity calculation, clique enumeration, some of the community detection algorithms, shortest path based algorithms, etc.

#### Expected results

Parallel versions of several (~10-30) graph algorithms in igraph.

#### Used technologies

C/C++, OpenMP

#### Mentor

Gabor Csardi

