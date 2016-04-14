**Shaun**

Today I worked on how we would be documenting our results and presenting them afterwards, starting with unit testing. After discussing with the other members what our inputs/outputs and any other necessary details that needed to be recorded, I designed a simple excel sheet that would at a glance show where the program was failing, under what inputs, what we actually expected from it and possible causes.
 
This also allows us to identify what types of tests are most "rewarding" in terms of finding bugs within our program, and we can in turn compare them against the "theoretical" gains for the given testing technique. The format of the sheet will serve for all forms of tests and will work with the program flow chart I have started this week.
 
The plan for next week is to begin path coverage testing preparation as I have already broken the ladder program up into its residual parts and identified branches. After which I'll come up with test cases to allow us to cover all statements/paths and reduce it by taking out scenarios that are not logical possibilities relative to function of the program, (ladders that have a 2nd step smaller than the first step etc.).
 
**Cillian**

Today I looked back over the original file, renaming and updating the main programme to make the flow chart clearer and to lessen confusion with the file name. I then worked with Bernard to come up with simple boundary values to be used for testing. This led us to the conclusion that we would need a programme that would generate a large amount of numbers to be tested. Myself and Filip looked over a basic version to do this and more needs to be done to allow for more robust inputs.
 
**Filip**

The random number generation program will automate the testing process and allow us to be able to check the behaviour of the program for large test cases. Version 1 will allow the tester to choose whether the array in in ascending or random order. The next version will replace the array with a linked list as we will be generating negative numbers, thus the size of the test cases will need to be changed dynamically. As well as making sure that there is no repetition in the array.
The proposed Gantt Chart table will give the project a very clear testing development and execution path.

![Gantt Chart](http://i.imgur.com/PBoIxnE.png)

**Bernard**

I made changes/finished writing the Unit Test Driver for the readInLadder function.  The driver now displays more in-depth information about the array created.  It also has a stub function for returning the difference in height between steps (set to 1).  If the stub is not executed, then the driver will print out 0 for the difference.sdfs
   I also started looking into what test cases we would want to run with the unit test.  I had to consider what array sizes would be significant to test and would be our boundary values.  I had to consider what combination of inputs to the array would test the different conditions and paths of the readInLadder function.  This was just a quick first draft to gathering test cases so that I could let Cillian and Philip know the kinds of test cases that their random number generation program would need to make, and help Shaun format  his excel sheet.  In the next meeting we will take a more formal approach to gathering our test cases.  My initial test case draft will be linked after this blog has been posted.
