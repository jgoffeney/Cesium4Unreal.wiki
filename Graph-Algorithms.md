[[Back|General Topics]]

## Parallel Single Source Shortest Path Algorithm

### References

* [Wikipedia](https://en.wikipedia.org/wiki/Parallel_single-source_shortest_path_algorithm)


### Dijkstra Overview

The standard method of Dijkstra builds a graph a node at a time by keeping track of the node with the current smallest cost back to the source. That node is added to the graph. The path cost's of its children are computed, added to the queue (if they are not already part of the graph) and then again the node with the smallest cost is picked and the cycle repeats until all nodes have been added to the graph.    

### Delta Stepping Algorithm

#### Description

The Delta Stepping method differs in that rather than updating the graph based the node with the current minimum path cost from the source, it looks at a bucket of nodes which all have the current minimum source path costs within a value of _delta_.  It further prioritizes the children of these nodes based on being _light_ or _heavy_ which means the edge weight from a parent to its child is less than or equal to _delta_ (_light_) or greater than _delta_ (_heavy_).     

The algorithm sorts the current path distance costs into buckets _B_ of size _delta_ and each major iteration will examine the non-empty bucket with the least distance costs.  Within the inner iteration the nodes within the bucket performs relaxation on the children with _light_ edges with nodes while _heavy_ edges are added to a temporary container _R_. The current bucket is then set to empty.  However, during the relaxation step child nodes are sorted into buckets if their path costs are updated.  This means some child nodes will be added into the current bucket. The inner loop will repeat until it is empty.  

After the inner loops are complete as the current bucket is empty then all the _heavy_ edges in _R_ are relaxed. The child nodes will possibly be sorted into _B_ and then the next outer loop proceeds until _B_ is empty.  Note: the _heavy_ edge nodes that fall into the current bucket are not reconsidered until the next outer loop. 

A difference from Dijkstra is for the original algorithm once a node is added to the graph it is considered complete because its current path cost is guaranteed to be the least path cost.  For the Delta Stepping method this guarantee does not exist so any nodes may be reprocessed until the relaxation stage no longer finds any new lesser path costs.

The parallelization comes from relaxing all the light edges found during an inner loop concurrently.         


_tent_ : the array of the current cost from the source for each node
_delta_: acts as the size for each bucket and to determine is an edge weight is "light" or "heavy" 
_B_: the array of buckets 
_R_: a temporary set of nodes


##### Initialization

* Set all elements of _tent_ to _inf_ as all nodes have indeterminant path costs at this point.

##### Functions

* _getPathCost(node parent, node child): float_:
  *  return _tent[parent]_ + edgeCost(parent, child)

* _isEdgeLight(node u, node v, float delta) : bool_
  * return true if the edge cost of u to v is less than or equal to delta 

* _findRequests(set<node> nodeBucket, int lightOrHeavy, float delta): set<pair<node, float> >_
  * for each node parent in the nodeBucket:
    * for each node child of parent:
    * if lightOrHeavy is _light_ and isEdgeLight(parent, child, delta):
      * create a pair of the child node _v_ and its path cost through         

* _relax(node currentNode, float costThroughParent)_
  * If the current value of _costThroughParent_ is less then the value of _tent[currentNode]_:
    * Remove _currentNode_ from its current bucket in _B_
    * Add _currentNode_ to its new bucket
    * Set _tent[currentNode]_ to _cost_      

* _relaxRequests(set(node) requests)_
  * 




 




