The Dgraph class represents a directional weighted graph. in this class you can build a graph, add new nodes, connect 2 nodes, remove nodes or edges from the graph and to get the number of the nodes and edges that in the graph and a list of them.

The class have:

1. features:
* **node_hash** - is a collection of HashMap of nodes in the graph.
* **counter** - count the number of changes that made in the graph

2. empty constructor:
* DGraph()- this constructor initializes an empty hash map and the counter to 0.

3. Getters and setters:
* **getNode-** this method returns null if the node does not exist, else returns the given node.
* **getEdge-** this method returns null if the edge does not exist, else returns the given edge.

4. function:
* **addNode-** this method adds the node to the graph, if the key already exists it returns an error.
* **connect-** this method initializes a new edge and adds the same edge to the hash map of the source node.
* **getV-** this method returns a collection of all the nodes in the graph.
* **getE-** this method returns a collection of all the edges that getting out of the given node.
* **removeNode-** this method delete the node (with the given ID) from the graph - and removes all edges which starts or ends at this node.
* **removeEdge-** this method delete the given edge from the graph.
* **nodeSize-** this method returns the number of vertices (nodes) in the graph.
* **edgeSize-** this method returns the number of edges (assume directional graph).
* **getMC-** this method returns the Mode Count - for testing changes in the graph.
* **toString-** this method prints the graph(just the keys of the nodes) as a string. For example- "2 3 4 " (with a ' ' between every key and at the end of the string).

additionally We also have "Unit test" for Dgraph, called 'DgraphTest'.