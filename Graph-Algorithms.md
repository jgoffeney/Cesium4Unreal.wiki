[[Back|General Topics]]

## Parallel Single Source Shortest Path Algorithm

### References

* [Wikipedia](https://en.wikipedia.org/wiki/Parallel_single-source_shortest_path_algorithm)

### Delta Stepping Algorithm

#### Description

The method works by considering 

_tent_ : the array of the current cost from the source for each node
_R_: a temporary set of nodes


##### Initialization

* Set all elements of _tent_ to _inf_ as all nodes have indeterminant path costs at this point.

##### Functions

* _relax(node w, float cost)_
  * If the current value of _cost_ is less then the value of _tent[w]_:
    * Remove _w_ from its current bucket in _B_
    * Add _w_ to its new bucket
    * Set _tent[w]_ to _cost_      






 




