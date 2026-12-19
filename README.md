# Rush 01: Skyscrapers

A C program that solves the **Skyscrapers** puzzle from the 42 C Piscine. Give it the "view" numbers around the edge of a grid and it fills in the height of every building.

Built by a team of two at 42 Kuala Lumpur. It uses only `write`, `malloc` and `free`.

## The puzzle

Fill an N×N grid so that:

1. every cell holds a height from 1 to N,
2. every row and every column contains each height exactly once, and
3. every number around the edge is correct. Each number says how many buildings you can see when you look along that row or column from that side. A taller building hides every shorter one behind it.

For example, the row `1 2 3 4` shows four buildings from the left (each one is taller than the last) but only one from the right, because the `4` hides the rest.

The subject asks for a 4×4 grid. This solver also accepts other sizes (see [Limitations](#limitations)).

## Input

The program takes **one argument**: 4×N numbers separated by single spaces, in this order:

| Numbers | View |
|---|---|
| 1 to N | from the top, one per column, left to right |
| N+1 to 2N | from the bottom, one per column, left to right |
| 2N+1 to 3N | from the left, one per row, top to bottom |
| 3N+1 to 4N | from the right, one per row, top to bottom |

N is worked out from how many numbers you pass: 16 numbers give a 4×4 grid, 20 numbers give 5×5.

For `"4 3 2 1 1 2 2 2 4 3 2 1 1 2 2 2"` the clues sit around the grid like this, with the solution inside:

```
            4 3 2 1
          +---------+
        4 | 1 2 3 4 | 1
        3 | 2 3 4 1 | 2
        2 | 3 4 1 2 | 2
        1 | 4 1 2 3 | 2
          +---------+
            1 2 2 2
```

## Output

- **Solution found:** the grid, one row per line, heights separated by single spaces.
- **Anything else:** `Error` followed by a newline. This covers a wrong number of arguments, a badly formatted string (anything other than digits separated by single spaces, with a count that fits a grid) and clues that have no solution.
- **Several solutions:** only the first one found is printed. Rows are tried in ascending order, so it is the solution that comes first when the grid is read row by row.

## Build and run

```sh
cc -Wall -Wextra -Werror -o rush01 *.c
./rush01 "<4×N numbers>"
```

The example from above:

```sh
$ ./rush01 "4 3 2 1 1 2 2 2 4 3 2 1 1 2 2 2"
1 2 3 4
2 3 4 1
3 4 1 2
4 1 2 3
```

A 5×5 grid (20 numbers):

```sh
$ ./rush01 "5 4 3 2 1 1 2 2 2 2 5 4 3 2 1 1 2 2 2 2"
1 2 3 4 5
2 3 4 5 1
3 4 5 1 2
4 5 1 2 3
5 1 2 3 4
```

Impossible clues, too few numbers, and no argument at all:

```sh
$ ./rush01 "1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1"
Error
$ ./rush01 "4 3 2 1"
Error
$ ./rush01
Error
```

## How it works

The solver is a backtracking search over rows.

1. `main` works out N from the length of the string, checks the format and allocates an N×N grid.
2. `solve` fills the grid one row at a time. For the current row it starts from `1 2 ... N` and steps through every permutation in ascending order (`ft_next_permutation`) until it reaches `N ... 2 1` (`is_last_comb`).
3. A permutation is accepted only if it matches that row's left and right clues (`check_left_right`) and repeats no height already used in the same column above it (`check_element`). Visible buildings are counted by `ft_check_visible`, which walks along the line and counts each new tallest building.
4. Once the last row is placed, the column clues are checked (`check_top_bot`). If they all match, the grid is printed (`ft_print`) and the search stops.
5. If a row runs out of permutations, it is cleared (`reset_row`) and the search backtracks to the previous row. If the first row runs out, there is no solution and `Error` is printed.

## Project files

| File | What it does |
|---|---|
| `main.c` | `main`, input validation (`ft_size`, `check`) and the backtracking search (`solve`) |
| `ft_check.c` | counts visible buildings and checks the row and column clues |
| `ft_check_repeated_element.c` | `check_element`: no repeated height in a column |
| `ft_next_value.c` | next-permutation helpers |
| `ft_output.c` | `ft_print` and `ft_error` |
| `ft_str.c` | small string and row helpers |
| `header.h` | prototypes |

## Limitations

- N is worked out from the number of values and every value is a single digit, so the largest grid is 9×9.
- Speed: 4×4 and 5×5 puzzles solve instantly, and 6×6 in a few seconds at most. 7×7 to 9×9 grids are accepted, but none of the test puzzles of those sizes finished within 15 seconds. Column clues are only checked once the grid is full, so the search space grows factorially with N.

## Notes

- All files pass `norminette` (version 3.3.60).
- If you are a 42 student working on Rush01, use this to learn from, but write your own solution.

## Authors

- Ho Jun Hong ([@junbuan](https://github.com/junbuan))
- Zhuo Heng Heng
