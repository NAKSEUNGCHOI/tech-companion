## Stack

### Daily Temperatures

Use the stack as a waiting room of days that haven't seen a warmer day yet. Iterating through the array, push the temp and index into a stack if the stack is empty or the new temperature is less than the top of the stack. Otherwise, subtract the top of the stack from the current index and add this value to the vector's index and pop the stack. 
