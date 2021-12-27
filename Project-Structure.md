# src
* ## DiGraph
    a class which represents a graph.
* ## DistanceReturnedData
    a designated class which is used to contain the data about the distance and shortest path from node 'A' to node 'B'
* ## GraphAlgo
    a class which contains the actions that can be performed on the graph
* ## main
    a given class to test the algorithms
* ## minHeap_aid
    minHeap_aid is a modified min-heap data structure which is used for dijkstra distance calculations algorithm - it returns the next
    node based on the lowest current distance it takes to reach it.
    insertion and extraction complexity: O(log(n))

* ## NodeData
    a class which represents a node.

# tests
* ## AlgoTest
    a special class made to test GraphAlgo functions such as TSP, isConnected and ect..
* ## test_DiGraph
    a special class made to test DiGraph functions such as add node, add edge and ect..
* ## test_NodeData
    a special class made to test NodeData functions like set node's tag or node's location