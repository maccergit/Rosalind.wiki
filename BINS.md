This proved to be a real pain, and shows why we don't "roll our own" binary search code - even if we know the technique well, it's still a pain to get it exactly right.  Also, the problem statement is vague on an important detail, and we have to make an unwarranted assumption about that detail to produce the correct result.

### 01, 02

After a couple of tries to make the binary search failed, I fell back to a plain old linear search - which turned out to be plenty fast for the the given problem.  The second version simply cleans up the code a bit.

### 03

Ok - now for a real binary search.  It turns out there are several nuances and edge conditions that complicate a binary search, and while the sample data does not show those special cases, the actual test data does.  A good example is what to do for duplicated values - while the problem statement is silent on this, it appears there is a requirement that the resulting index be the earliest possible index for that value, and not simply any index that brings up that value (incidentally, that matches what a linear search would do - just more efficiently).  Even with AI help, it took a lot of diagnostic prints and unit test cases to narrow down the areas of code that were producing the incorrect results.  DON'T TRUST AI GENERATED CODE - in many cases, AI suggestions introduced regressions that caused existing unit test cases that ran fine to start failing.

Some gotchas : The values need to be converted to integers and not left as strings.  While the linear search was OK, as it used an equality test to find the value, the binary search uses a less-than test - and string collation does not match integer collation ("95" is considered larger than "103").  Rosalind uses indexes starting with "1" (1-based indexing), but Python lists start with "0" (0-based indexing) - to keep things from getting too complex, it's easiest to do everything the Python way, and then convert indexes to 1-based indexing just before writing out the results - but it's easy to forget this last step.

### 04

Python provides a "bisect" library that contains the binary search logic, so we avoid "off by 1" issues and other common code mistakes.  The included "bisect_left" function will return an index that can be used to insert a value, while leaving the current sorted order of the data unchanged.  In other words, it provides the first index of a matching value, or an index before the next largest value if the value being searched for is not found.  However, this means we will need to the check the value that corresponds to the returned index to know if the value was found or not.  Also, if the value is larger than all the other values, it would be added to the end of the list - but that means the resulting index is actually not a valid index in the list - need to check for that.

TODO - binary search using Python libraries

TODO - hash-table search - does not require input to already be sorted