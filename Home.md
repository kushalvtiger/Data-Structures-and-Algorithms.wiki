# Welcome to the Data-Structures-and-Algorithms wiki!

## Techniques
### Complexity
* O(1) < O(log n)< O(n)<O(n log n)<O(n^2)< O(2^n) <O(n!)
* O(big O) is the upper bound (Standard).
* Ω(Omega) is the lower bound.
* Θ(Theta) is the tight bound when O == Ω. 
### Algorithms and Data Structure Quick Reference 
| Data Structure|Space | Get  | Find | Put | Del |
| ------------- |:----:|:----:| ----:|----:|----:|
| Array         | n    |  1   |   n  | n/1 | n/1 |
| Stack         | n    |  n   |   n  |  1  |  1  |
| Queue         | n    |  n   |   n  |  1  |  1  |
| S Linked List | n    |  n   |   n  |  1  |  1  |
| D Linked List | n    |  n   |   n  |  1  |  1  |
| Hash Table    | n    |  1   |   1  |  1  |  1  |
| Heaps         | n    |     |     |    |    |
| Tries         | n    |     |     |    |    |
| Graphs        | n    |     |     |    |    |
| Binary Search | n    |log n |log n |log n|log n|
| DFS           | n    |
| BFS           | n    |   
| Merge Sort    | n    | n log n |
| Quick Sort    |log n | n log n |
| Bubble Sort   | 1    | n ^ 2   |

### Workflows
* **Listen**: Pay attention to details and discuss inputs, output, and assumptions. 
* **Example**: Draw an example and discuss edge cases ( Simple example and others with edge cases).
* **Brute-Force**: State a brute force algorithm and discuss its big O.
* **Optimization**: Walk through the entire thought process (Most Important Step)
  - Look for unused information
  - See if any hidden patterns can be leveraged. 
  - See if you can break it and then fix it. 
  - Some Standard Techniques
    - Check for Bottlenecks, Unnecessary Work, and Duplicated Work.  
    - Approach it naturally rather than technically.  
    - Build on base case.
    - Simplify and generalize.
  - Handle incorrect directions by stepping back and listening to hints; building on that is key. 
  - Brainstorm Data Structures
  - Discuss Time Vs. Space Complexity
  - Achieve the Best Conceivable Runtime
* **Implement**: Second Most Important Step
  - Correctness
  - Efficient
  - Simple
  - Modular
  - Maintainable and Readable. 
  - Validation and Error Handling
* **Testing**: Start with Happy Path and address Edge Cases individually.  

  


## Data Structures
### Binary and Bit Manipulation
| Primitives    |2^n    | Signed          | Values                     |
| ------------- |:-----:|:---------------:| --------------------------:|
| Nibble        | 2^4   | -2^3 to 2^3 -1  |   16 or -8 to + 7.         |
| Byte          | 2^8   | -2^7 to 2^7 -1  |   256 or -128 to +127.     |
| Short         | 2^16  | -2^15 to 2^15-1 |65,536 or -32768 to + 32767 |
| Integer       | 2^32  | -2^31 to 2^31-1 |-2,147,483,648:2,147,483,647|
| Long          | 2^64  | -2^63 to 2^63-1 |                            |
| Float         | 2^128 |-2^127 to 2^127-1|                            |
| Double        | 2^256 |-2^255 to 2^255-1|                            |
* Bit Manipulation
  - AND(&): `0010 & 0100 = 0000`
  - OR(|): `0011 | 0101 = 0111`
  - XOR(^): `0011 ^ 0101 = 0110`
  - NOT(~): `~0010 = 1101`
  - Left Shift(<<): `0010<<1 = 0100; 2 << 1 = 4`
  - Right Shift(>>): `0100>>1 = 0010; 4 >> 1 = 2`


### Arrays
* A linear collection of data values accessible at numbered indices, starting at 0. 
* They are of two types dynamic(python, js, and ArrayList in Java) and static(Array of fixed length).
* Dynamic array implementation is amortized to achieve constant time insertion at the end. Resizing factor varies but it is 2 in Java. 
* Efficient for constant time look up at given index and beginning and at the end.
* Constant time removal can also be achieved by swapping the element with the last element and removing it.  
### Strings
* Strings are generally stored as an array of integers mapping each character to its ASCII value.
* String concatenation is O(n^2) operation as a new String is built by copying over the old string and adding a new string. Use StringBuilder. 
* In most languages, Strings are immutable.   
* Casting a character to int will give its ASCII value. And these values can be subtracted or added to create a limited array of characters for counting and manipulation. 
* In C++, Strings can be manipulated in other recent languages, they are literals in String Pool. 
  - int asciiA = 'A';
  - int[] lowerCaseLetters = new int[26]; lowerCaseLetter[char* -'a']++; // Results in char - 97 (a) which will be the location of char.
  - There are a total of 128 characters that can constitute a String.
  - Notable ones
    - A-Z (65-90)
    - a-z (97-122)
    - 0-1 (48-57) 
### Linked Lists
* Concept of Nodes and Pointers
* Traversing
  - Edge Cases: Empty List, Cycle, Single Node, Two Pointer Technique (Palindrome or Circles), Head, Tail, Merge, Split, Runners 
  - ```
     def iterative_traversal(head):
     current = head
     while current:
        print(current.value)
        current = current.next
  - ```
     def recursive_traversal(node):
     if node is None:
        return
     print(node.value)
     recursive_traversal(node.next)
* Operations
  - Insertion, Deletion, Reversing, Cycling, Doubly Linked List


### Stacks
* Last in, First Out
* Push, Pop, Peek, and Search useful in Depth First Search (Inorder, preorder, postorder).

### Queues
* Fast in, First Out
* enqueue, dequeue, Peek, and Search are useful in Breadth First Search. (Level Order).
* In dequeues, insertion and deletion can be done on both ends. 

### Graphs
* Trees: 
  - K-ary tree, Complete Tree, Perfect Tree, Blalnces and Unbalanced Trees, Full Tree. 
* Graphs
  - Graph Cycle, Acyclic Graph, Cyclic Graph, Directed Graph, Undirected Graph, Connected Graph (Strongly and Weakly). 
  - Can be represented using Adjacency Matrix or Adjacency List. 
* Binary Tree:
  - Each node has at most two children: left and right.
  - The left child is smaller or equal in value, and the right child is greater.
  - It can efficiently search, sort, and organize hierarchical data.
* Binary Search Tree (BST):
  - A binary tree where the value of each node is more significant than all values in its left subtree and smaller than all values in its right subtree.
  - It allows for efficient search, insertion, and deletion operations.
* AVL Tree:
  - A self-balancing binary search tree where the heights of the left and right subtrees differ by at most one.
  - It maintains balance during insertions and deletions, ensuring efficient operations.
* Red-Black Tree:
  - A self-balancing binary search tree with additional color attributes for each node.
  - It ensures balanced height and guarantees efficient operations.
* B-Tree:
  - A self-balancing tree that maintains sorted data optimized for disk access.
  - It is commonly used in databases and file systems to efficiently store large amounts of data.
* Heap:
  - A binary tree where each node satisfies the heap property (either min-heap or max-heap).
  - It efficiently finds the minimum or maximum element in constant time or performs heap-based sorting algorithms.
* Trie (Prefix Tree):
  - A tree-like structure often used for efficient string searching and prefix matching.
  - It stores words or keys by using each character as a node and links them to form words or keys.
* Segment Tree:
  - A specialized tree structure used for efficient range query operations on an array or sequence.
  - It allows for quick computations of aggregations like sum, minimum, maximum, etc., over specific ranges.
* Quadtree:
  - A tree structure commonly used for spatial partitioning of two-dimensional space.
  - It recursively divides space into quadrants, allowing efficient search and retrieval of objects in the spatial domain.

### Tables
* HashTables
* Dictionary

### Collections
* List
  - ArrayList: Implements the List interface using a dynamic array.
  - LinkedList: Implements the List and Queue interfaces using a doubly-linked list.
* Set
  - HashSet: Implements the Set interface using a hash table.
  - TreeSet: Implements the Set interface using a self-balancing binary search tree.
* Stack
* Queue
  - PriorityQueue: Implements the Queue interface using a priority heap.
* Dqueue
* Map
  - HashMap: Implements the Map interface using a hash table.
  - TreeMap: Implements the Map interface using a self-balancing binary search tree.
  - LinkedHashMap: Implements the Map interface using a hash table with linked list entries to maintain order.
* Utilities
 - Python: Lists, Sets, Tuples, Dictionaries, Strings, Collections
 - Java: Collections, Arrays
## Algorithms
### Searching
### Sorting
### Traversals
### Bit Manipulation
### Logic and Math
### Recursion
### Dynamic Programming 

