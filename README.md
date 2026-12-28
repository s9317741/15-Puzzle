# 15-Puzzle Solver

A C++ solver for the 15-puzzle, using IDA* with the Manhattan distance heuristic.

It checks whether the board can be solved, finds the shortest solution, prints every board along the way and then the list of moves.

## Build

**Visual Studio 2017 or later:** open `15-puzzle/15-puzzle.sln` and run it.

**g++:**

```sh
g++ -O2 -o 15-puzzle 15-puzzle/15-puzzle/15-puzzle.cpp
```

## Usage

Run the program. There are no command-line options; the board is picked in `RandomPuzzle()`:

```cpp
int num = 3;   // 0-4, one of the five built-in boards
```

To solve your own board, edit one of the `temp` arrays there. List the tiles row by row and use `0` for the blank.

Output for board 3 (34 moves), shortened:

```text
 5  2  7  4
 3  1 12  0
10 13  9  6
14  8 11 15

 5  2  7  4
 3  1  0 12
10 13  9  6
14  8 11 15
...
31. Right
32. Right
33. Down
34. Down
```

The moves say which way the blank goes. If the board can't be solved, it prints `No solution`.

## How it works

IDA* is a depth-first search with a cost limit:

1. Start with the limit set to the heuristic value of the first board.
2. Search depth-first and cut any path where `moves so far + Manhattan distance` is over the limit.
3. If nothing was found, raise the limit to the smallest value that went over, and search again.

Manhattan distance never overestimates, so the first solution found is the shortest. Boards already on the current path are skipped to avoid going in circles.

## License

[Apache 2.0](LICENSE)
