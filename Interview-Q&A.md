# Coding 

## Easy

## Medium 

## Hard

<br/> 

--------------------

# Brain Teasers

## Easy

### Sudoku Sub-Grid
Explain how you would fill in one 3x3 sub-grid in Sudoku algorithmically with each horizontal, vertical, and diagonal adding up to 15. 

<br />

**Example:**

|a|b|c|
|:---|:---|:---|
|**d**|**e**|**f**|
|**g**|**h**|**i**|

Horizontally:

1. a + b + c = 15
2. d + e + f = 15 
3. g + h + i = 15

Vertically:

1. a + d + g = 15
2. b + e + h = 15 
3. c + f + i = 15

Diagonally:

1. a + e + i = 15
2. g + e + c = 15

<br /> 

**Solution:**

1) Find all of the possible combinations adding up to 15

1 + 9 + 5, 2 + 8 + 5, 3 + 7 + 5, 4 + 6 + 5 

2) Keep track of how many unique combinations each number can be apart of

In the above example, 5 is used 4 times

3) Note how many combinations each square requires

|3|2|3|
|:---|:---|:---|
|**2**|**4**|**2**|
|**3**|**2**|**3**|

4) Fill in each square according to how many times each number can be used

Since 5 can be used 4 times, it would be placed in the center cell

<br />

***

### 10x10x10 Rubik's Cube 
You have a 10x10x10 Rubik's Cube (composed of 1x1x1 cubes). The outside is painted red. How many cubes are painted red?

<br />

**Solution:**

Do **NOT** try to count the cubes on the outside. That will be extremely difficult. Instead, count the cubes that are not painted red, the inside cubes. Each direction (x, y, and z) of the inside has 8 cubes (10 total - 2 outside). Therefore, the dimension of all the inner cubes without paint is 8x8x8 = 512. Subtract 512 inner cubes from the total number of cubes (1000 - 512), and your result is 412. 

<br />

## Medium

## Hard

<br/> 

--------------------

# Theory/Technology