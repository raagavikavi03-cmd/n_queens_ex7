# README

## Program Title

N-Queens Problem Using Backtracking

## Objective

To solve the N-Queens problem using the Backtracking algorithm by placing N queens on an N × N chessboard such that no two queens attack each other.

## Problem Statement

The N-Queens problem requires placing N queens on an N × N chessboard so that:

* No two queens are placed in the same row.
* No two queens are placed in the same column.
* No two queens are placed on the same diagonal.

The program finds all possible valid solutions and counts the number of backtracking steps.

## Algorithm

1. Start placing queens from the first row.
2. For each row, check every column.
3. Verify whether placing a queen is safe by checking:

   * Same column.
   * Left diagonal.
   * Right diagonal.
4. If the position is safe, place the queen and move to the next row.
5. If no safe position is found, backtrack and try another column.
6. Repeat until all valid solutions are found.
7. Display all solutions for N = 4 and the total number of solutions for N = 6 and N = 8.

## Input

Number of queens (N).

Example:

```text
N = 4
```

## Output

* Number of valid solutions.
* Number of backtracking operations.
* Chessboard representation of all solutions for N = 4.

## Time Complexity

**O(N!)**

## Space Complexity

**O(N)**

## Language Used

Python 3

## Conclusion

The Backtracking algorithm efficiently solves the N-Queens problem by exploring only valid queen placements and backtracking whenever a conflict occurs. It successfully generates all possible solutions while avoiding invalid configurations.
