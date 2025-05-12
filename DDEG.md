This is a somewhat more involved graph problem (they get harder as we move down the tree).

### 01

Here, we roll our own adjacency lists for each vertex, and then find the degrees of the neighbors (from the adjacency list) and sum them up.

### 02

Here, we use the utility module to read the file into a networkx graph, and then use the provided graph routines to find neighbors and get the desired sums.