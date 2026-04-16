# task2_self_study
## Overview
This project implements the max-heap data structure and heap sort algorithm in Python. It includes core heap operations and an efficient in-place sorting solution.

## Heap Introduction
- A complete binary tree satisfying the heap property
- Max-heap: parent node value > child node values
- Common operations: heapify, build_heap, insert, extract_max

## Heap Sort
### Time Complexity
O(n log n) (best / average / worst case)

### Space Complexity
O(1) (in-place sorting)

### Core Steps
1. Build a max-heap from the input array
2. Swap root with last element
3. Reduce heap size and heapify the root
4. Repeat until sorted

## Code Structure
- `heapify()`: maintain heap structure
- `heap_sort()`: main sorting logic
- Test case with sample data

## How to Run
```bash
python heap_sort.py
