![](http://i393.photobucket.com/albums/pp17/tetrad-cmu/Wiki/Graph%20Box/Graph%20Box_zpspwbgilfm.png)

The graph box contains a causal graph. A graph box that is the child of any other box will contain a direct copy of the graph its parent box contains.

# Possible Parent Boxes
* Another graph box
* A graph manipulation box
* A search box
* A parametric model box
* An instantiated model box
* An updater box

# Possible Child Boxes
* Another graph box
* A graph manipulation box
* A search box
* A parametric model box
* A comparison box
* A data box
* A knowledge box

# Directed Acyclic Graphs
A directed acyclic graph, or DAG, is a directed graph containing no cycles.  DAGs can be used to create any causal model, and are the only kind of graph accepted by a Bayes parametric model.

![](http://i393.photobucket.com/albums/pp17/tetrad-cmu/Wiki/Graph%20Box/Graph%20Box%20editor_zpsowslayws.png) If you choose to create a DAG, a structure editor will open. If you choose the random DAG option, Tetrad will create a graph for you according to your specifications.  You can specify the number of measured and latent nodes in the graph, the maximum number of total edges in the graph, the maximum indegree, outdegree, and degree of each node, and whether you would like the graph to be connected.  Additionally, you can specify whether you would like Tetrad to guarantee that your graph contains the maximum number of edges possible.  (Depending on your specifications for maximum degree, this may be less than the maximum number of edges you specified.)  After Tetrad generates your graph, you can manually edit it.