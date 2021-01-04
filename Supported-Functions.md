# Supported Functions 
This project consists of 2 public classes:
1. DiGraph - representation of the directed weighted graph itself
2. GraphAlgo - representations of the algorithmic queries on the graph.
 
These classes support the following functions:

## DiGraph
```
- v_size() - returns the number of vertices in the graph.
- e_size() - returns the number of edges in the graph.
- get_all_v() - returns a dict of all the vertices in the graph.
- all_in_edges_of_node() - returns a dictionary of all the edges directed to the node (empty dictionary if doesn't exist in the graph).
- all_out_edges_of_node() - returns a dictionary of all the edges directed from the node, (empty dictionary if node doesn't exist in graph).
- get_mc() - returns the number of actions preformed on the graph
- add_edge() - returns true if and edge from id1 to id2 doesn't exist and a new one is created, false otherwise.
- add_node() - returns true if successfully created, false otherwise.
- remove_node() - returns true if the node was removed successfully, false otherwise.
- remove_edge() - returns true if the edge was removed successfully, false otherwise.
```


## GraphAlgo
```
- get_graph() - returns directed weighted graph.
- load_from_json() - allows loading a graph from a JSON formatted file, and initialize the graph if loaded successfully to the DiGraph. (returns true/false).
- save_to_json() - allows saving the current DiGraph graph in a JSON format. (returns true/false).
- shortest_path() - returns the shortest path distance between src to dst, as well a list of the path itself.
- connected_component() - returns a list of all nodes in the connected component of the given node.
- connected_components() - list of lists - each list in the list that is returned, contains all nodes that are connected to each other in some path, it means that for each 2 nodes A and B, there is a path from A to B and there is a path from B to A.
```

Do notice - a full explanation about each and every function appears inside it in the code itself.