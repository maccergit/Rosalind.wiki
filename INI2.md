This is the first step in a very long journey and is pretty easy - it provides small taste of what is to come.

### 001

Just a simple program to read in a couple numbers and write out the sum of the squares.  However, to follow the steps of : 
1. read the input data
2. process the input data
3. write the results as an output file

requires some boiler plate code and introduces some Python concepts, such as using the "with" construct to ensure the file being used is properly closed, even if an exception is thrown.

In addition, the code also shows the idea of running against the data provided in the example and verifying the result of processing that data matches the result provided in the example.  If this fails, then we have missed something (our algorithm is incorrect, or the data is not correctly formatted, or whatever...), and we are not likely to get a good solution for the main problem data.