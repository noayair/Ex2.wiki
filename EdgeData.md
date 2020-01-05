represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.

The class have:

features:
* **src-** the node from which I came.
* **dest-** a node to which I go.
* **weight-** the weight of the edge.
* **info-** indicates which node I came from, used for functions in Graph_Algo.
* **tag-** indicates if I was already at this edge or not, used for functions in Graph_Algo

1. 3 constructor:
* default constructor.
* EdgeData(int src , int dest , double weight)
* EdgeData(int src , int dest , double weight , String info , int tag).

2.Getters and setters.

3.function:
*  **toString()** - Function that prints the EdgeData as a string. for example- "src: 1 dest: 2".