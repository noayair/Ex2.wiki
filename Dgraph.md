The Dgraph class represents a directional weighted graph. in this class you can build a graph, add new nodes, connect 2 nodes, remove nodes or edges from the graph and to get the number of the nodes and edges that in the graph and a list of them.

**HashMap**
HashMap is part of Java's collection. It provides the basic implementation of the Map interface of Java. It stores the data in (Key, Value) pairs. To access a value one must know its key. HashMap is known as HashMap because it uses a technique called Hashing. Hashing is a technique of converting a large String to small String that represents the same String. A shorter value helps in indexing and faster searches. HashSet also uses HashMap internally. It internally uses a link list to store key-value pairs already explained in HashSet in detail and further articles. We chose to use hashmap because acts on the graph in O(1).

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
* **toString-** this method prints the graph(the keys and the edges) as a string. For example- "key: 1, edges: [src: 1 dest: 2, src: 1 dest: 4] key: 2,  key: 3, edges: [src: 3 dest: 1]".

additionally We also have "Unit test" for Dgraph, called 'DgraphTest'.