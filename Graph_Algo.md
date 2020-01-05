This class implemets graph_algorithms. Contains a set of algorithems and methods that can be performed on a given graph.

The class have:

A graph on which to make the functions in class.

1. 2 constructor:
* default constructor.
* Graph_Algo(graph g).

2. Getters and setters.

3.function:
* **init-** Init a graph from file.
* **save-** Saves the graph to a file.
* **isConnected-** Returns true if and only if there is a valid path from every node to each.
* **shortestPathDist-** returns the length of the shortest path between src to dest. https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
* **shortestPath-** returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest
* **TSP-** computes a relatively short path which visit each node in the targets List.
* **copy()-** compute a deep copy of this graph.
* **toString()-** function that prints the Graph_algo as a string.

additionally We also have "Unit test" for Graph_algo, called 'Graph_algoTest'.