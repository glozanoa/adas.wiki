Welcome to the algorithms wiki!

# Dependences
* Boost (`Program Options` library)
* C++ Compiler with `OpenMP` support (almost all)

## Developed Algorithms and Data Structures

### Sort Algorithms
+ Sort with comparison
    
| Algorithm | Efficiency   | Serial | Multi-thread |
|-----------|:------------:|:------:|:-----------:|
| bubble    | `O(n^2)`     | `YES`  | `YES`       |
| bibubble  |              | `YES`  | `YES`       |
| insertion | `O(n^2)`     | `YES`  | `YES`       |
| selection | `O(n^2)`     | `YES`  | `YES`       |
| merge     |              | `YES`  |             |
| heap_sort | `O(n log n)` | `YES`  |             |
| quicksort | `O(n log n)` | `YES`  |             |
    
+ Sort without comparison
    
| Algorithm | Efficiency | Serial | Multi-thread |
|-----------|------------|:------:|-------------|
| counting  | `O(n)`     | `YES`  | `NO`        |

### Search Algorithms

| Algorithm      | Efficiency | Serial | Multi-thread |
|----------------|:----------:|:------:|:-----------:|
| secuential     | `O(n)`     | `YES`  | `NO`        |
| binary_search  |            | `YES`  | `YES`       |
| min_element    | `O(n)`     | `YES`  | `YES`        |
| max_element    | `O(n)`     | `YES`  | `YES`        |
| minmax_element | `O(n)`     | `YES`  | `NO`        |



### Data Structures: 
`BST<T>`, `Node<T>`, `BinaryNode<T>`, `Heap<T>`, `Stack<T>`, `Queue<T>`, `Matrix<T>`, `BinaryTree<T>`, `Tree<T>`, `Graph<T>`, `Partition<T>`





# Usage
There are several examples (in [tests](https://github.com/glozanoa/algorithms/tree/master/tests) directory) that show you how you can use developed algorithms and  data structures.

```
EXAMPLES STRUCTURE
|- base   # This directory contains examples of how to use defined data structures
|- sort   # This directory contains examples of how to use sort algorithms
|- seach  # This directory contains examples of how to use search algorithms
|- data   # This directory contains data to test algorithms efficiency
```

# Compilation
* To compile all examples:
```bash
make all
```

* To compile examples of `sort` algorithms:
```bash
make sort
```

* To compile examples of `search` algorithms:
```bash
make search
```
* To compile examples that test data structures:
```bash
make base
```

* To compile a particular example:

```bash
make EXAMPLE_NAME
```

# Utilities
In [dgen](https://github.com/glozanoa/algorithms/tree/master/dgen) (*data generator*) directory you can find useful **python** scripts to generate random data to test algorithms efficiency.

To learn more about what does a script do, run:

```bash
    python3 PATH2SCRIPT -h
```

