## Stack

### Daily Temperatures

Use the stack as a waiting room of days that haven't seen a warmer day yet. Iterating through the array, push the temp and index into a stack if the stack is empty or the new temperature is less than the top of the stack. Otherwise, subtract the top of the stack from the current index and add this value to the vector's index and pop the stack.

## Binary Search

### search a 2D array

There must be a condition check in between two while loops, which is when the target is not within any row's range. Look at the example below. If the value falls between 3 to 10 in the first row, the first while loop wouldn't go out of bound and crash in the next loop  
