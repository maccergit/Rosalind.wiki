We've been working with files all along, but this poses some interesting variations.

### 001

Read the input file and write the output file at the same time, skipping over lines by using a line counter that is updated as we read lines.

### 002

However, we don't always have the luxury of being able to process lines "one at a time" - this version reads the entire file as a sequence of lines (so that [x for x in the_sequence] would be a list of lines) - and then we can use Python slicing to skip the unwanted lines and write the remaining lines back out.

It's actually not clear if the reading and writing will happen in parallel, or what buffering may be done, or other details - the actual details of reading/writing the individual lines are managed by Python.  I would expect this kind of streaming to be very fast.