[[Back|General Topics]]

## Parallel Execution

Since C++17 the C++ spec has included definitions for parallel processing.

### Policies

Included in _std::execution_, policies are passed to functions to indicate how the data should be processed. It is designed to be extendable to target different architectures.

* _sequenced_policy seq_ : forces an algorithm to be run sequentially (not in parallel)
* _parallel_policy par_ : indicates an algorithm can be run in the calling thread or in a separate thread created by the library for parallel execution 
* _parallel_unsequenced_policy par_unseq_ : indicates an algorithm may be parallelized, vectorized or migrated across threads.  Element accesses are unsequenced within and across threads.  
* _unsequenced_policy unseq_ : indicates an algorithm can be run on the same thread but vectorized via special instructions

### Transform

The _std::transform_ function can be used as a basis for running parallel algorithms.  

Define a base function. 

```cpp
```

Run the function in parallel via _std::transform_.

```cpp
```