# AlgoProject-
Npuzzle_Project 
The 8-puzzle problem is a puzzle popularized by Sam Loyd in the 1870s. It is played on a 3-by-3 grid with 8 
square blocks labeled 1 through 8 and a blank square. Your goal is to rearrange the blocks so that they are in 
order. You are permitted to slide blocks horizontally or vertically into the blank square. The following shows a 
sequence of legal moves from an initial board position (left) to the goal position (right).

## Main Goals in Details

Your task is to read in a file containing an N puzzle with (N) numbered tiles and one blank space – representing 
an initial state. To solve the following puzzle:
1. First, detect whether the board is solvable or not. If not solvable, then no feasible solution for the given 
puzzle.
2. If solvable, then your objective is to get the shortest path to get the final solution from the initial board 
using A* as a search algorithm as the following: 
a. Convert the given puzzle into tree while applying the A* search algorithm on it to get the least 
number of movements that can be needed while the searching process to get the goal state.
Where each node in the search tree represents an arrangement of tiles (one board state), for 
example the initial given state will be the graph’s root. 
