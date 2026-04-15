🌳 Unique Binary Search Trees II

📌 Problem

Given an integer n, return all the structurally unique BSTs (Binary Search Trees) that store values from 1 to n.

Each tree must follow BST rules:
Left subtree < root
Right subtree > root

🔗 LeetCode: 95. Unique Binary Search Trees II

💡 Approach

We use Recursion (Divide & Conquer):

Choose each number i as root.

Recursively build:

Left subtree from [start … i-1]

Right subtree from [i+1 … end]

Combine all possible left & right subtrees.

🧠 Key Insight

Every number becomes root once, and all combinations of left/right subtrees produce unique BSTs
