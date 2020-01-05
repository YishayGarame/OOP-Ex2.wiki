Welcome to the OOPgrapEX2 wiki!

This assignment is about creating a weight graph and find the shortest path using algorithm Dijkstra and  onother functions!


# dataStructure:

## Node 
Implements Node_data which This interface represents the set of operations applicable on a 
node (vertex) in a (directional) weighted graph.

### Implemented Functions:
* public int getKey() - Return the key (id) associated with this node.
* public Point3D getLocation()- Return the location (if applicable) of this node, if none return null.
* public void setLocation(Point3D p) - gets a Point3d and Allows changing this node's location.
* public double getWeight() - Return the weight associated with this node.
* public void setWeight(double w) - given a double number sets this node's weight (changeable)
* public String getInfo() - return the remark (meta data) associated with this node.
* public void setInfo(String s) - given a String sets this node's info (changeable)
* public int getTag() - Temporal data (in our example an Integer value )which is used by algorithms 
* public void setTag(int t) - Allows setting the "tag" value for temporal marking of a node
* public boolean equals(Object o) - given an object, if its an instance of node_data, checks if it has the same key value as this node
* public String toString() - return String of Node key and its Info 

## Edge
Implements edge_data which This interface represents the set of operations applicable on a directional edge,(contains node_data src & node_data dest) in a (directional) weighted graph.

### Implemented Functions:
* public int getSrc() - Returns the id of the source node of this edge.
* public int getDest() - Returns the id of the destination node of this edge
* public double getWeight() - Returns the weight of this edge (positive value).
* public String getInfo() - return the remark (meta data) associated with this edge.
* public void setInfo(String s) - given a simple String sets this edge's info (changeable)
* public int getTag() - Temporal data (aka color: e,g, white, gray, black) which can be used by algorithms
* public int setTag(int t) - given a simple sets this edge's tag (changeable)
* public String toString() - Returns a String value of this Edge, the key and weight of the source and destination 

## Dgraph
Implements graph, Serializable which This interface represents a directional weighted graph. The interface has a road-system or communication network in mind - and should support a large number of nodes (over 100,000).
The implementation should be based on an efficient compact representation (should NOT be based on a n*n matrix).                   

### Implemented Functions:      
* public node_data getNode(int key) - given a simple int, returns the node_data by the node_id(key), null if none.
* public edge_data getEdge(int src, int dest) - Returns the data of the edge (node src, node dest), null if none.  
* public void addNode(node_data n) - given a node, adds a new node to the graph with the given node_data values
* public void connect(int src, int dest, double w) - given src key, dest key and double weight, Connects an edge with weight w between node src to node dest.
     > param src - the source of the edge.
     > param dest - the destination of the edge.
     > param w - positive weight representing the cost (aka time, price, etc) between src-->dest. 
* public Collection<node_data> getV() - Returns a pointer (shallow copy) of the collection representing all 
    the nodes in the graph. 
* public Collection<edge_data> getE(int node_id) - Given a node id, returns a pointer (shallow copy) of the collection representing all the edges starting from the given source node_id 
* public node_data removeNode(int key) - Deletes the node (with the given ID) from the graph - and removes all edges that start or end with this node.  |V|=n, as all the edges should be removed, returns the data of the removed node (null if none). 
* public edge_data removeEdge(int src, int dest) - Deletes the given edge from the graph, returns the data of the removed edge (null if none).
* public int nodeSize() -Returns the number of vertices (nodes) in the graph
* public int edgeSize() - Returns the number of edges (assume directional graph).
* public int getMC() - Returns the Mode Count(number of changes in the graph) for testing purposes

## Comperator
Implements Comparator<node_data> .
* Compares between the weight of two node_datas .


# algorithms package

## Graph_Algo 
Implements implements graph_algorithms which This empty class represents the set of graph-theory algorithms.

### Implemented Functions: 
* public void init(graph g) - given a  Graph, initiates this set of algorithms on the parameter - graph.
* public graph copy() - Compute a deep copy of this graph.
* public void init(String file_name) - given a String representing a file, initiates a graph from the file
* public void save(String file_name) - given a String representing a file, saves the graph to the file
* public boolean isConnected() - Returns true if and only if (iff) there is a valid path from EVREY node to each other node. NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).
* public double shortestPathDist(int src, int dest) - given int src and dest, returns the length of the shortest path between src to dest
	 > param src - start node
	 > param dest - end (target) node
* public List<node_data> shortestPath(int src, int dest) - given an int src and dest, returns the the shortest path between src to dest - as an ordered List of nodes:
	 > src--> n1-->n2-->...dest
	 > param src - start node
	 > param dest - end (target) node
* public List<node_data> TSP(List<Integer> targets) - given a List of Integers, computes a relatively short path which visits each node in the targets List. You can visit a node more than once, and there is no need to return to source node - just a simple path going over all nodes in the list.

# GUI_Graph
The GUI_Graph class Extends JFrame and implements ActionListener. In this class we implement functions that are used present a Graph in a graphic window.

>In this class the user can send his own graph that he built and call Gui_Graph to draw the graph in a graphic window. The user can also open an empty graphic window and build a graph. You can also run algorithms on every graph represented in the graphic window.

>Represented on the menu bar are three options
     1. File - where you can save the existing graph or load a graph from a file
     2. Algorithms- Contains four different algorithms that you can run on the existing graph
     3. Build Graph Options- Contains four different options all pertaining to building a graph or adding on to         
        an existing one.


## 
