NodeData-
 the class this class represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.

The class have:
    key - the id of the node.
    weight - the weight of the node.
    location - the location of the node.
    info - indicates which node I came from, used for functions in Graph_Algo.
    tag - indicates if I was already at this vertex or not, used for functions in Graph_Algo.
    HashMap<Integer,edge_data> - hash map of all the edges that emerge from the node

**HashMap**
We chose to use hashmap because 


1. 4 constructors:
  * Defult constractor.

  * NodeData (int key , double weight , Point3D location , String info , int tag).

  * NodeData(int key).

  * NodeData(int key , Point3D p).

2. Getters and setters.

3. Functions:
* **add_edge**- add a new edge to the hash map.

* **getE()**- This method return a pointer (shallow copy) for the collection representing all the edges getting out of the 
given node (all the edges starting (source) at the given node).

* **remove_node**- Delete the node (with the given ID) from the graph ,and removes all edges which starts or ends at this 
node.

* **remove_edge**-  Delete the edge from the graph.

*  **edgeSize()**- the number of edges (assume directional graph).

* **toString()**- function that prints the Node as a string.

