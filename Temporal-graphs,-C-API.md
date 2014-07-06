### Introduction

Note: as a first step, we handle growing graphs, i.e. no vertices and edges are ever deleted from the graph.

We use discrete time points, numbered continuously from zero up. `IGRAPH_BEGINNING` marks the beginning of time, and `IGRAPH_END` the end of time. All vertices and edges are added between `IGRAPH_BEGINNING` and `IGRAPH_END`.

Every graph has a `now` cursor, which points to a time point. All graph operations work on the graph, as it is at the time of `now`. There are operations to query and set the `now` cursor.

Vertices and edges are added _before_ a time step, i.e. a vertex added _in_ time step 5, is in fact added _before_ time step 5, and is present in the graph, if `now` is set to 5.

### Compatibility

By default igraph graphs are not temporal, in other words we assume that there is a single time step (`IGRAPH_BEGINNING`) when all vertices and edges were added to a graph.

### Creating temporal graphs

```c
int igraph_create_temporal(igraph_t *graph,
                              const igraph_vector_t *edges,
                              igraph_integer_t n, igraph_bool_t directed,
                              const igraph_vector_time_t *e_active,
                              const igraph_vector_time_t *e_inactive,
                              const igraph_vector_time_t *v_active,
                              const igraph_vector_time_t *v_inactive);
```

Temporal graphs can also be _created_ by adding vertices/edges with time information to a (non-temporal) graph. The non-temporal vertices and edges are assumed to be present from the beginning to the end.

```c
int igraph_add_vertices_at(igraph_data_type_temp_t *graph,
                igraph_integer_t nv, const igraph_vector_time_t *v_active,
                const igraph_vector_time_t *v_inactive, void *attr);
```

```c
int igraph_add_edges_at(igraph_data_type_temp_t *graph,
                const igraph_vector_t *edges,
                const igraph_vector_time_t *e_active,
                const igraph_vector_time_t *e_inactive, void *attr);
```

### Query temporal information



### Iterating over time

### Slicing in place

This essentially means setting the `now` cursor. 

### Slicing 
