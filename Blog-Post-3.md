### Shaun:
After breaking the main class file up into sections for designing the program flow chart last week, I started off this week by
drawing out a rough sketch for the chart and then double checking my logic against the code. When I was happy with this I tried 
to design it in visio making the paths available as easy to read as possible, making small revisions to it until even if someone who had not looked 
at the program could understand the flow.

Logical breakdown of the code

![Logical Breakdown](http://i.imgur.com/73VokDT.png)

Program Flow Chart

![Program Flow chart](http://i.imgur.com/RRFS1cj.png)

Having done this, I modified a previously done Prolog project to find all possible routes give a list of roads, as well as the shortest one. This mapped perfectly onto what I was trying to achieve here so it had saved me some work. All I had to do was input the connections between nodes and adjust some of the pl "facts" so when working the route out it would allow looping at least once. 

[https://github.com/CillianM/Software-Testing-Assignment/blob/master/ProgramFlow.pl](Prolog results)
Some of the initial results are attached through the above url as well as the source, with explanations. 

The next step for me is to convert this flow chart into a DDPATH chart and then reduce that to its simplest form,  after which I'll choose my test cases to make sure every possible "logical" statement/path is taken and executed. I will hold off until we are happy with our test cases for unit testing. 

### Bernard:
After coming up with a rough list of test cases http://i.imgur.com/1eJ5dBu.jpg in the last meeting, I finished the RandomNumberGenerator started by Fillip and Cillian.  I made it so that the program could generate a wider selection of values, and that we could choose these values.  For example we can choose wether or not it can generate negative numbers, and we could also choose if we wanted the numbers to be sequential or not.

I passed the finished generator to the others who then made a modified version of the readInLadder unit test (called UnitTest_readInLadderPlus) which will run the unit test directly from the random number generator’s output file.  This was done to improve the automation of the tests, which will make doing some equivalence testing easier.
Tomorrow we plan to finalise our test cases and begin running the tests.


### Cillian:
Over today i looked over the cases necessary for boundary and equivalence testing. Boundary testing revolves around choosing test cases on the very edge of what would be passable by the programme and then going past that to see how it performs.

With how the ladder programme works there isn’t really any boundary in some of the tests but in others the boundaries weren’t physical they were logical.

When looking at the unit for readInLadder the only thing that stopped the programme from completing was arrays of sizes larger than 32bits. If we kept within this then there wasn’t any problem. Any unacceptable entries were handled by the programme and it allowed for as many entries as required so that the programme would complete (larger arrays were created using the randomNumberGenerator created by Filip and Bernard). This unit was bounded by logical quantities rather than physical.

Looking at the isLarger unit there were similar findings there. Anything i tested (as long as it was in the correct syntax) was handled by the programme. This was also bounded by logical quantities as anything larger than 32bits was not accepted.

Equivalence was something that could be ran through quickly here. As the programme is only limited by logical boundaries there is potentially no end to the values entered (within the correct syntax).

If readInLadder can create an array of size 354418684 (which i tried and it worked) there is no end to the size of the array physically. The inputs themselves to the array are handled in such a way that the programme will terminate only after correctly formed entries have been put in to fill the array. So again if you can put high and low negatives and positives into the array then it will work every time.

Once again, isLarger is a similar story. Equivalence is easy to test as values are logically bound so as long as the entries are correctly formed 1 and 2 can be put it or 2147483647 and 2147483646 can be.




### Filip:
Once Bernard created additional functionality for the RandomNumberGenerator, I started looking into how we could use it to automate the unit tests so that we would get close to strong equivalence testing, ie the Cartesian Product of test cases.  I wrote a made a version of the readInLadder unit test that could read in its inputs as strings from the generator’s output file.  This will allow us to easily and quickly run multiple equivalence tests. In addition I have modified the program Decision Table:

![Decision Tables](https://drive.google.com/file/d/0BwYru7g0OtaeOVFPcXBDYi01Rnc/view?usp=sharing)

I also went through all the lecture material and made a plan of what we have left to do and a list of a couple topics that we should keep in mind for the presentation. This will help focus us in our meeting tomorrow, to make sure that the entire group is on the same page and happy with our progress.
