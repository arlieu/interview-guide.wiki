# Sorting

## Bubblesorts
**Definition:** Simple comparison based algorithms. Each pair of adjacent elements are compared and swapped, if need be.

**When to Use:**
* Need a simple sorting method
* Time complexity is not a concern

**Complexity:**

||Time|Space|
|:---|:---|:---|
|**Best**|Ω(n)||
|**Average**|θ(n<sup>2</sup>)||
|**Worst**|O(n<sup>2</sup>)|O(1)|

<br/>

## Simple Sorts
**Definition:** Efficient sort when there is a small number of elements, but inefficient on larger sets.

### Insertion Sort
Each element of an unsorted array is placed in sorted order, one by one, until all elements are sorted. Can be done in-place, but requires shifting.

**When to Use:**
* Small number of elements to sort
* Elements are nearly in sorted order
* Number of writes is not restricted (outperforms selection sort)

**Complexity:**

||Time|Space|
|:---|:---|:---|
|**Best**|Ω(n)||
|**Average**|θ(n<sup>2</sup>)||
|**Worst**|O(n<sup>2</sup>)|O(1)|

<br/>

### Selection Sort
Finds the minimum element in the array and swaps it with the current position, which starts out at the beginning of the array and is incremented after each minimum element is found until the end of the array is reached.

**When to Use:**
* Small number of elements to sort
* Performance is important
  * Smaller number of writes 

**Complexity:**

||Time|Space|
|:---|:---|:---|
|**Best**|Ω(n<sup>2</sup>)||
|**Average**|θ(n<sup>2</sup>)||
|**Worst**|O(n<sup>2</sup>)|O(1)|
***
<br/>

# Graphing