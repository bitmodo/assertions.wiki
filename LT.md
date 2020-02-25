A simple check to see if one value is less than another.
This is basically a cleaner and more expressive way of writing `Left < Right`.

If the values are not meant to be directly compared, don't use this macro.
It compares the values directly without checking for special types.
This means that things like floating point inaccuracy is likely if you do use this.

**Arguments:**
 - `Left`: The left hand side of the expression.
 - `Right`: The right hand side of the expression.

**Example:**
```c
Assert(LT(0, 1));  // Passes
Assert(LT(1, 1));  // Fails
Assert(LT(1, 0));  // Fails
```