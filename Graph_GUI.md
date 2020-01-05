The package contains class named Graph_GUI. this class can show graph and algorithms actions on it and draw them on the screen. All change in the graph opens a new screen with the updated graph

The class have:

1. constructor:
* default constructor.
* Graph_GUI (graph g)

2. function:

* **addNode** - add a new node to the graph with the given key and location. If a node with the same key already exists, then we will see an error. Also if the user enters a number that exceeds the range(-100,100), then we will see an error.
           
* **add_edge**- return the data of the edge whit the given src, dest, weight. If user adds a edge whose source is from a node  that does not exist, or its destination from a node that does not exist, then we will see an error. Also, If the weight is negative ,then we will see an error.

* **removeNode**- Delete the node (with the given ID) from the graph and removes all edges which starts or ends at this node.
If the user deletes a point that does not exist, then we will see an error.

* **removeEdge**- Delete the edge from the graph (with the given src, dest). If user adds a edge whose source is from a node  that does not exist, or its destination from a node that does not exist, then we will see an error

* **save**- Saves the graph in screen to a file.

* **up**- Init a graph from file.

* **isConnected**- Returns true if and only if there is a valid path from evrey node to each.

* **shortestPathDist**- returns the length of the shortest path between src to dest. If there is no way to get from one another node to another node, then we will see that the path is infinite.

* **shortestPath**- returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest. if there is no way to get from one another node to another node, then we will see that the path is null.

* **TSP**- computes a relatively short path which visit each node in the targets List. as you can visit a node more than once, and there is no need to return to source node, just a simple path going over all nodes in the list.
The user should enter the list like that- **number,number**.

* **DrawGraph**- The function opens a screen and draws the graph there.

  The nodes are marked in blue and write their key. 

  The edge painted red and are written in the middle of their weight.

  The yellow points indicate the direction of the edge, The point will be closer to the destination.

![גרף](https://user-images.githubusercontent.com/57597109/71783613-d0819b00-2ff1-11ea-9c29-b5c54e6b9586.jpeg)



