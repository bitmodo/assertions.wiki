A simple check to see if a value is equal to zero.
This is basically a cleaner and more expressive way of writing `Value == 0`.

This can be useful for when you want to check if a pointer is null.

**Arguments:**
 - `Value`: The value to compare with zero.

**Example:**
```c
Assert(Zero(0));  // Passes
Assert(Zero(1));  // Fails
```