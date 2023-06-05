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
### Queues
### Trees
### Heaps
### Tries
### Graphs
### Collections

## Algorithms
### Searching
### Sorting
### Traversals
### Bit Manipulation
### Logic and Math
### Recursion
### Dynamic Programming 

