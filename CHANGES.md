# BST Implementation Changes

## Summary
Added two new member functions to the Binary Search Tree (BST) implementation:
1. `GetHeight()` - Returns the height of the BST
2. `SplitBalance()` - Rebalances the BST using split-balancing algorithm

## Detailed Changes

### BST.h (Header File)

#### Public Function Declarations (Lines 32-33)
```cpp
int GetHeight();
void SplitBalance();
```

#### Private Helper Function Declarations (Lines 49-50)
```cpp
int CalcHeight(TNode* curNode);
void BuildBalancedTree(TNode*& curNode, int sortedArray[], int start, int end);
```

### BST.cpp (Implementation File)

#### CalcHeight() - Helper Function (Lines 220-233)
```cpp
int BST::CalcHeight(TNode* curNode) {
  // Helper function to recursively calculate height of subtree
  if (curNode == NULL) {
    return -1;
  } else {
    int leftHeight = CalcHeight(curNode->left);
    int rightHeight = CalcHeight(curNode->right);
    if (leftHeight > rightHeight) {
      return leftHeight + 1;
    } else {
      return rightHeight + 1;
    }
  }
}
```

**Purpose**: Recursively calculates the height of a subtree rooted at curNode.

**Returns**:
- `-1` if curNode is NULL (empty tree)
- Maximum of left and right subtree heights + 1

#### GetHeight() - Public Function (Lines 235-238)
```cpp
int BST::GetHeight() {
  // Returns the height of the BST
  return CalcHeight(root);
}
```

**Purpose**: Returns the height of the entire BST.

**Definition**: Height is the maximum number of edges from root to any leaf.
- Empty tree: height = -1
- Single node: height = 0
- Multiple nodes: height = max edges from root to deepest leaf

#### BuildBalancedTree() - Helper Function (Lines 240-253)
```cpp
void BST::BuildBalancedTree(TNode*& curNode, int sortedArray[], int start, int end) {
  // Helper function to recursively build a balanced tree from sorted array
  if (start > end) {
    curNode = NULL;
  } else {
    int mid = (start + end) / 2;
    curNode = new TNode;
    curNode->item = sortedArray[mid];
    curNode->left = NULL;
    curNode->right = NULL;
    BuildBalancedTree(curNode->left, sortedArray, start, mid - 1);
    BuildBalancedTree(curNode->right, sortedArray, mid + 1, end);
  }
}
```

**Purpose**: Recursively builds a balanced BST from a sorted array using the split-balancing algorithm.

**Algorithm**:
1. Find middle element of array segment
2. Make it the root of the current subtree
3. Recursively build left subtree from left half
4. Recursively build right subtree from right half

#### SplitBalance() - Public Function (Lines 255-277)
```cpp
void BST::SplitBalance() {
  // Rebalances the BST using split-balancing algorithm
  int sortedArray[10000];
  int index = 0;

  // Use in-order traversal to get sorted elements
  ResetTree(IN_ORDER);
  while (!TravEmpty()) {
    sortedArray[index] = GetNextItem();
    index = index + 1;
  }

  int numElements = index;

  // Destroy current tree
  DestroyNodes(root);
  root = NULL;

  // Build balanced tree from sorted array
  if (numElements > 0) {
    BuildBalancedTree(root, sortedArray, 0, numElements - 1);
  }
}
```

**Purpose**: Rebalances the entire BST to minimize height.

**Algorithm**:
1. Extract all elements in sorted order using in-order traversal
2. Store elements in fixed-size array (capacity: 10,000 elements)
3. Destroy the existing tree structure
4. Rebuild tree using split-balancing algorithm

**Performance**: Supports up to 10,000 elements as specified in requirements.

## Implementation Notes

1. All variables are explicitly initialized as required
2. Function signatures match specifications exactly
3. Uses existing BST infrastructure (ResetTree, GetNextItem, DestroyNodes)
4. Split-balancing creates a perfectly balanced tree from sorted data
5. Fixed-size array approach avoids dynamic memory management complexity

## Testing Recommendations

To test GetHeight():
```cpp
BST testTree;
// Empty tree: should return -1
cout << testTree.GetHeight() << endl;

testTree.PutItem(5);
// Single node: should return 0
cout << testTree.GetHeight() << endl;

testTree.PutItem(3);
testTree.PutItem(7);
// Balanced tree with 3 nodes: should return 1
cout << testTree.GetHeight() << endl;
```

To test SplitBalance():
```cpp
BST unbalancedTree;
// Create unbalanced tree
for (int i = 1; i <= 10; i++) {
    unbalancedTree.PutItem(i);
}
cout << "Before: " << unbalancedTree.GetHeight() << endl; // Should be 9

unbalancedTree.SplitBalance();
cout << "After: " << unbalancedTree.GetHeight() << endl;  // Should be 3
```
