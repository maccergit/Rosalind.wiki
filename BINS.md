This proved to be a real pain, and shows why we don't "roll our own" binary search code - even if we know the technique well, it's still a pain to get it exactly right.  Also, the problem statement is vague on an important detail, and we have to make an unwarranted assumption about that detail to produce the correct result.

### 01, 02

After a couple of tries to make the binary search failed, I fell back to a plain old linear search - which turned out to be plenty fast for the the given problem.  The second version simply cleans up the code a bit.

### 03

Ok - now for a real binary search.  It turns out there are several nuances and edge conditions that complicate a binary search, and while the sample data does not show those special cases, the actual test data does.  A good example is what to do for duplicated values - while the problem statement is silent on this, it appears there is a requirement that the resulting index be the earliest possible index for that value, and not simply any index that brings up that value (incidentally, that matches what a linear search would do - just more efficiently).  Even with AI help, it took a lot of diagnostic prints and unit test cases to narrow down the areas of code that were producing the incorrect results.  DON'T TRUST AI GENERATED CODE - in many cases, AI suggestions introduced regressions that caused existing unit test cases that ran fine to start failing.

TODO - binary search using Python libraries

TODO - hash-table search - does not require input to already be sorted