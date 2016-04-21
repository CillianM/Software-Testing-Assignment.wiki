### Final Blog 

Having completed our test cases and evaluated our results, we have made the following observations and have documented the reasons for these suggestions in our report.  

- Sanitize the inputs:
 There should be a check for non-integer values, ie strings. The program successfully checks for values below zero and
 values less than the preceding step. One suggestion would be to change int's to doubles, there is nothing to say that the 
 steps will always be whole numbers. More of a design comment.

- Put an artificial limit on the size of ladders. Highly doubtful that someone will ever design a ladder with 2^32 steps
  so a reasonable limit to prevent the program from crashing by going over a 32 bit value for the array length. 200 steps should suffice.
 
- Program flow
 In terms of the decision path coverage, all paths are used, however some are repeated. Again more a question of style/good programming practice. For instance the check for values less than 1 are repeated in two sections. This should probably be given its own function for readability and ease of updating.