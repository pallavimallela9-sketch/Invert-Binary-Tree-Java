# Invert Binary Tree - Java

## Problem Statement

Given the root of a binary tree, invert the tree.

Inverting a binary tree means swapping the left and right
children of every node.

## Example

### Original Tree

        4
       / \
      2   7
     / \ / \
    1  3 6  9

### Inverted Tree

        4
       / \
      7   2
     / \ / \
    9  6 3  1

## Approach

The solution uses recursion.

For every node:

1. Swap the left and right children.
2. Invert the left subtree.
3. Invert the right subtree.
4. Continue until all nodes are processed.

## Complexity

- Time Complexity: O(n)
- Space Complexity: O(n)

The space is used by the recursion stack.

## Language

Java

## Algorithm

Recursion

## Data Structure

Binary Tree

## Author

M. Pallavi
