## Stack

### Daily Temperatures

Use the stack as a waiting room of days that haven't seen a warmer day yet. Iterating through the array, push the temp and index into a stack if the stack is empty or the new temperature is less than the top of the stack. Otherwise, subtract the top of the stack from the current index and add this value to the vector's index and pop the stack.

## Binary Search

### search a 2D array

There must be a condition check in between two while loops, which is when the target is not within any row's range. Look at the example below. If the value falls between 3 to 10 in the first row, the first while loop wouldn't go out of bound and crash in the next loop

### Search In Rotated Sorted Array

- Find if either left or right is sorted
- For the sorted side, check if the target is in between `mid` and `the side itself`.
- Move either left or right to `mid + 1` or `mid - 1` depending on where the target falls into in 2. above.

## Sliding Windows

Sliding window is for questions shaped like this:

> [!NOTE]
> Given an array (or string), find the best contiguous chunk: the longest, shortest, largest sum, or one that meets some condition.


### Longest Substring Without Repeating Characters

Some data structures such as `std::unordered_set`, `std::unordered_map`, `std::vector` are utilized with sliding windows.
Thing about the posibility of utilizing a data structure to insert/find/erase depending on the conditions.
