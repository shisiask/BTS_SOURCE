# Binary Search Tree (BST) Implementation

A comprehensive C++ implementation of a Binary Search Tree with advanced features including height calculation and tree balancing.

## Overview

This project provides a complete BST implementation with standard operations (insert, delete, search, traversal) and enhanced functionality for tree analysis and optimization.

## Files

- **BST.h** - Header file containing class declarations and structure definitions
- **BST.cpp** - Implementation file with all BST functions
- **CLQueue.h** - Circular linked queue header (used for tree traversal)
- **CLQueue.cpp** - Queue implementation
- **main.cpp** - Example usage and testing
- **CHANGES.md** - Detailed documentation of recent modifications

## Features

### Core BST Operations

- **Insert** - Add new elements to the tree
- **Delete** - Remove elements from the tree
- **Search** - Find elements in the tree
- **Traversal** - Support for pre-order, in-order, and post-order traversals
- **Copy Constructor** - Deep copy of tree structures
- **Destructor** - Automatic memory cleanup

### Advanced Features

#### GetHeight()
Returns the height of the binary search tree.

**Definition**: Height is the maximum number of edges required to travel from the root node to any of its descendants.

**Return Values**:
- `-1` for an empty tree
- `0` for a single-node tree
- `n` for the maximum edge count from root to deepest leaf

**Example**:
```cpp
BST myBST;
myBST.PutItem(14);
myBST.PutItem(5);
myBST.PutItem(8);
myBST.PutItem(12);
myBST.PutItem(10);
cout << myBST.GetHeight(); // Returns 4
```

#### SplitBalance()
Rebalances the BST using the split-balancing algorithm.

**Purpose**: Transforms an unbalanced tree into a perfectly balanced tree, minimizing the height and optimizing search performance.

**Algorithm**:
1. Extract all elements in sorted order
2. Rebuild tree by repeatedly splitting the sorted sequence
3. Middle element becomes root, recursively process left and right halves

**Capacity**: Supports up to 10,000 elements

**Example**:
```cpp
BST unbalanced;
// Insert sequential data (creates worst-case unbalanced tree)
for (int i = 1; i <= 100; i++) {
    unbalanced.PutItem(i);
}
cout << "Height before: " << unbalanced.GetHeight() << endl; // 99

unbalanced.SplitBalance();
cout << "Height after: " << unbalanced.GetHeight() << endl;  // 6
```

## Data Structures

### TNode Structure
```cpp
struct TNode {
  int item;       // Data value
  TNode *left;    // Pointer to left child
  TNode *right;   // Pointer to right child
};
```

### OrderType Enumeration
```cpp
enum OrderType {
  PRE_ORDER,    // Visit root, left, right
  IN_ORDER,     // Visit left, root, right (sorted order)
  POST_ORDER    // Visit left, right, root
};
```

## Public Interface

### Constructor & Destructor
```cpp
BST();                          // Default constructor
BST(const BST& originalBST);    // Copy constructor
~BST();                         // Destructor
```

### Basic Operations
```cpp
void PutItem(int newitem);      // Insert item
int GetItem(int gitem);         // Search for item
void DeleteItem(int ditem);     // Remove item
int GetLength();                // Count nodes
void MakeEmpty();               // Clear tree
bool IsEmpty();                 // Check if empty
bool IsFull();                  // Check if full
void PrintTree();               // Display tree (in-order)
```

### Traversal Operations
```cpp
void ResetTree(OrderType order); // Initialize traversal
int GetNextItem();               // Get next item in traversal
bool TravEmpty();                // Check if traversal complete
```

### Analysis & Optimization
```cpp
int GetHeight();                 // Calculate tree height
void SplitBalance();             // Rebalance the tree
```

## Compilation

Using g++:
```bash
g++ -o bst main.cpp BST.cpp CLQueue.cpp
```

Using Visual Studio / MSVC:
```bash
cl /EHsc main.cpp BST.cpp CLQueue.cpp
```

## Usage Example

```cpp
#include "BST.h"
#include <iostream>
using namespace std;

int main() {
    BST myBST;

    // Insert elements
    myBST.PutItem(6);
    myBST.PutItem(3);
    myBST.PutItem(7);
    myBST.PutItem(9);
    myBST.PutItem(5);
    myBST.PutItem(1);

    // Display tree
    cout << "Tree: ";
    myBST.PrintTree();  // Output: 1, 3, 5, 6, 7, 9

    // Check height
    cout << "Height: " << myBST.GetHeight() << endl;

    // Balance the tree
    myBST.SplitBalance();
    cout << "Height after balancing: " << myBST.GetHeight() << endl;

    // Traverse tree
    myBST.ResetTree(PRE_ORDER);
    cout << "Pre-order: ";
    while (!myBST.TravEmpty()) {
        cout << myBST.GetNextItem() << " ";
    }
    cout << endl;

    return 0;
}
```

## Performance

### Time Complexity

**Unbalanced Tree (Worst Case)**:
- Search: O(n)
- Insert: O(n)
- Delete: O(n)
- Height: O(n)

**Balanced Tree**:
- Search: O(log n)
- Insert: O(log n)
- Delete: O(log n)
- Height: O(n)

**SplitBalance Operation**:
- Time: O(n)
- Space: O(n)

### Space Complexity
- Tree storage: O(n)
- SplitBalance: O(n) for temporary array
- Maximum capacity: 10,000 elements

## Implementation Details

### Height Calculation
Uses recursive post-order traversal to compute height from the bottom up. Each node's height is 1 plus the maximum height of its children.

### Split-Balancing Algorithm
1. Performs in-order traversal to extract sorted sequence
2. Destroys existing tree structure
3. Recursively builds balanced tree:
   - Choose middle element as root
   - Left half becomes left subtree
   - Right half becomes right subtree
4. Results in a perfectly balanced tree with minimal height

## Requirements

- C++ compiler with C++98 or later support
- Standard Template Library (STL)
- No external dependencies beyond standard library

## Limitations

- Stores integer values only (can be templated for generic types)
- No duplicate values allowed
- SplitBalance limited to 10,000 elements
- No self-balancing during insertion (requires manual SplitBalance call)

## Author

Implementation for PC2 Assignment - Q3

## Version History

- **v1.1** - Added GetHeight() and SplitBalance() functions
- **v1.0** - Initial BST implementation with basic operations

## See Also

- **CHANGES.md** - Detailed change log with code snippets
- **main.cpp** - Example usage and test cases
