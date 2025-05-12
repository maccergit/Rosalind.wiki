This proved to be a real pain, and shows why we don't "roll our own" binary search code - even if we know the technique well, it's still a pain to get it exactly right.  Also, the problem statement is vague on an important detail, and we have to make an unwarranted assumption about that detail to produce the correct result.

### 01, 02

After a couple of tries to make the binary search failed, I fell back to a plain old linear search - which turned out to be plenty fast for the the given problem.  The second version simply cleans up the code a bit.

### 03

Ok - now for a real binary search.  It turns out there are several nuances and edge conditions that complicate a binary search, and while the sample data does not show those special cases, the actual test data does.  A good example is what to do for duplicated values - while the problem statement is silent on this, it appears there is a requirement that the resulting index be the earliest possible index for that value, and not simply any index that brings up that value (incidentally, that matches what a linear search would do - just more efficiently).  Even with AI help, it took a lot of diagnostic prints and unit test cases to narrow down the areas of code that were producing the incorrect results.  DON'T TRUST AI GENERATED CODE - in many cases, AI suggestions introduced regressions that caused existing unit test cases that ran fine to start failing.

Some gotchas : The values need to be converted to integers and not left as strings.  While the linear search was OK, as it used an equality test to find the value, the binary search uses a less-than test - and string collation does not match integer collation ("95" is considered larger than "103").  Rosalind uses indexes starting with "1" (1-based indexing), but Python lists start with "0" (0-based indexing) - to keep things from getting too complex, it's easiest to do everything the Python way, and then convert indexes to 1-based indexing just before writing out the results - but it's easy to forget this last step.

### 04

Python provides a "bisect" library that contains the binary search logic, so we avoid "off by 1" issues and other common code mistakes.  The included "bisect_left" function will return an index that can be used to insert a value, while leaving the current sorted order of the data unchanged.  In other words, it provides the first index of a matching value, or an index before the next largest value if the value being searched for is not found.  However, this means we will need to the check the value that corresponds to the returned index to know if the value was found or not.  Also, if the value is larger than all the other values, it would be added to the end of the list - but that means the resulting index is actually not a valid index in the list - need to check for that.

### 05

Another way of looking for items is to use a Python "dictionary" - which is essentially a "hash-table".  Hash-tables are well researched data structures allowing for very fast lookups - look up "hash-table" on the internet for more details.  Since we still want the indices in the original list of values, and we only want the first index when there are duplicate values, we need to jump through some hoops - although we can also simplify a bit, since we are no longer dealing with Python indices.  By counting from "1", we keep the Rosalind 1-based indexing - and we simply add the values are keys into the hash, and the indices as the associated value - but only if the key is not already there (which would be a duplicate - and we only need to first index).  Then, we just do lookups on each the provided values to find the corresponding index - or "-1" if the lookup fails.

Note that we could even process a list that was not in sorted order.  However, we would then need to be more specific about what to do about duplicate entries - we could match the results of a linear search, returning the index of the first matching item we found in the list.

### 06

Throwing an exception as an expected code path is considered poor style - exceptions should be reserved for unusual code cases where we can then do special handling to allow the program to keep running.  However, there are other ways to get values from a dictionary that don't throw exceptions if the value is not present in the dictionary.

### 07

An interesting approach to handling an item that is not found is to use a default value of "-1" for the resulting index - and Python provides a special type of dictionary where such a default can be specified - the "defaultdict" class in the "collections" library.