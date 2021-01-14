# Welcome to the EX3 wiki!
## About the assignment:
In the assignment, we implement a data structure of a directed weighted graph in Python. <br /> The implementation includes the class "DiGraph" that contains functions for use on a graph (such as adding or deleting an edge or a vertex or providing weight to the edge or position of the vertex in a two-dimensional graph).<br />In addition, the implementation includes the class "GraphAlgo" that contains functions for performing operations on a built graph (such as calculating the shortest distance and the shortest path from one vertex to another while considering the weights. also, you can find sub-connecting components of a specific vertex and find the connecting components of the entire graph). <br />then we compare with the NetworkX library the codes we wrote in Python. Moreover, we compare them to the codes that we wrote in Java.

## Classes:
### DiGraph
This class represents a weighted directed chart.<br />
The class allows you to use basic graph functions.<br />
There are a number of main and important functions:<br />
1. **all_in_edges_of_node** - this function returns a dictionary of all the vertices that connected to (into) the given vertex.<br />
    each vertex is represented using a number and a weight.
2. **all_out_edges_of_node** - this function returns a dictionary of all the vertices connected from the given vertex.<br />each node is represented each 
    vertex is represented using a number and a weight.
3. **add_edge** - this function adds an edge to the graph.
4. **add_node** - this function adds a node to the graph.
5. **remove_edge** - this function removes an edge from the graph.
6. **remove_node** - this function removes a node from the graph.
### GraphAlgo
This class represents a number of algorithms, which one can calculate things in a graph or determine its properties.<br />
There are a number of main and important functions:<br />
1. **shortest_path** - this function returns the shortest path from the given source vertex to the destination vertex using Dijkstra's Algorithm.
2. **connected_component** - this function finds the Strongly Connected Component(SCC) that node id1 is a part of using Tarjan's strongly connected components algorithm.
3. **connected_components** - this function finds all the Strongly Connected Component(SCC) in the graph using Tarjan's strongly connected components algorithm.
4. **plot_graph** - this function allows us to display the graph on the screen.


## The algorithms we use:
### Dijkstra's Shortest Path First algorithm
1. Mark all nodes unvisited. Create a set of all the unvisited nodes called the unvisited set.
2. Assign to every node a tentative distance value: set it to zero for our initial node and to infinity for all other nodes. Set the initial node as current.
3. For the current node, consider all of its unvisited neighbors and calculate their tentative distances through the current node. Compare the newly calculated tentative distance to the current assigned value and assign the smaller one. For example, if the current node A is marked with a distance of 6, and the edge connecting it with a neighbor B has a length 2, then the distance to B through A will be 6 + 2 = 8. If B was previously marked with a distance greater than 8 then change it to 8. Otherwise, the current value will be kept.
4. When we are done considering all of the unvisited neighbors of the current node, mark the current node as visited and remove it from the unvisited set. A visited node will never be checked again.
5. If the destination node has been marked visited (when planning a route between two specific nodes) or if the smallest tentative distance among the nodes in the unvisited set is infinity (when planning a complete traversal; occurs when there is no connection between the initial node and remaining unvisited nodes), then stop. The algorithm has finished.
6. Otherwise, select the unvisited node that is marked with the smallest tentative distance, set it as the new "current node", and go back to step 3.<br /><br />
When planning a route, it is actually not necessary to wait until the destination node is "visited" as above: the algorithm can stop once the destination node has the smallest tentative distance among all "unvisited" nodes (and thus could be selected as the next "current").

### Tarjan's strongly connected components algorithm
#### what is a strongly connected directed graph?
A directed graph is strongly connected if there is a path between all pairs of vertices.<br />A strongly connected component (SCC) of a directed graph is a maximal strongly connected subgraph.<br /> For example, there are 3 SCCs in the following graph.<br />

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/kosaraju.jpg)

Tarjan Algorithm is based on the following facts:
1. DFS search produces a DFS tree/forest
2. Strongly Connected Components form subtrees of the DFS tree.
3. If we can find the head of such subtrees, we can print/store all the nodes in that subtree (including head) and that will be one SCC.
4. There is no back edge from one SCC to another (There can be cross edges, but cross edges will not be used while processing the graph).

## Classes Hierarchy
![Untitled Diagram](https://user-images.githubusercontent.com/74138342/104132133-14854980-5384-11eb-8715-5caedef0fba3.jpg)

## Comparisons
### Shortest Path Comparison
We ran shortest_path() from 0 to the average node (Example: in the 20,000 node graph, it runs from 0 to 10,000).
![image](https://user-images.githubusercontent.com/74138342/104644679-bffd0980-56b6-11eb-8798-3581e7d30b43.png)
### Connected Componnent Comparison
We ran the connected_component() function only in python and java, we ran the program on the node with id = 1
![image](https://user-images.githubusercontent.com/74138342/104644352-58df5500-56b6-11eb-8c1c-89975793b534.png)
### Connected Components Comparison
We ran connected_components() for all the nodes in the graph
![image](https://user-images.githubusercontent.com/74138342/104644529-888e5d00-56b6-11eb-868c-2afd46be94fd.png)

