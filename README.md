# Exchange Sort in C++

A small program that sorts a `vector<int>` in ascending order using nested loops and manual swapping.

## How it works

1. The outer loop picks a position `i`.
2. The inner loop compares `v[i]` with every element after it (`v[j]`).
3. If `v[i]` is larger, the two are swapped.
4. After each outer pass, position `i` holds its final value.

## Exchange sort vs. bubble sort

Exchange sort compares a fixed position with each later element. Bubble sort compares **adjacent** elements (`v[j]` and `v[j+1]`), so the largest unsorted value moves to the end on each pass.

## Example

Input (set in the code):

    9 8 7 6 5 4 3 2 1

Output (printed one number per line):

    1 2 3 4 5 6 7 8 9

## Complexity

| Measure | Value |
|---|---|
| Time (best, average, worst) | O(n²) |
| Extra space | O(1) |

It always makes n(n-1)/2 comparisons, even on sorted input. For these 9 elements that is 36 comparisons, and since the input is fully reversed, also 36 swaps.

## Run it

    g++ "bubble sort in C++.cpp" -o sort
    ./sort

On Windows, run `.\sort.exe` instead of `./sort`.
