Another simple problem, along with some showing off...

### 001

This is the obvious approach - although it uses a list comprehension to do the looping and filtering.

### 002

This one skips the odd values.  However, counting by 2's requires starting on the first odd value.  Here, we use a neat C/C++/assembly trick to force this - the bitwise "or" forces the lowest order bit to be "1", which will leave odd values alone, and add 1 to even values.

### 003

This one uses the closed form equation to avoid looping - but we need odd values for both the start and stop values.  The start is easy - we just use the same method as above.  The stop is a bit trickier : the modulo 2 returns 1 or 0 for odd/even, subtracting from 1, flips it so that odd/even is 0 or 1.  Subtracting the result leaves an odd value alone, and turns an even value into the previous odd value.  This shows how it's possible to sometimes convert decision logic into boolean math.  This result has time complexity of O(1), instead of O(n) that the previous versions had.