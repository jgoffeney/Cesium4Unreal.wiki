[[Back|General Topics]]

## Parallel Execution

Since C++17 the C++ spec has included definitions for parallel processing.

### Policies

Included in _std::execution_, policies are passed to functions to indicate how the data should be processed. It is designed to be extendable to target different architectures.

* _sequenced_policy seq_
* _parallel_policy par_
* _parallel_unsequenced_policy par_unseq_ 
* _unsequenced_policy unseq_