### Cillian:
On Friday I worked with Bernard to construct the integration tests for the programme. We have 2 methods within the ladder class and then a main that uses an instantiation of the object. We needed to run 2 integrations tests to ensure the object as a whole works internally and then the object works externally with the main method. Bernard wrote both of the integration tests and (using the boundary and equivalence as a basis) I ran tests on each to ensure it worked the way it should. 

I first looked at the methods within the class to ensure they worked internally. Everything worked as expected and using the random number generator I was able to test the larger arrays successfully. The only difference I had between the unit tests and the integration tests were that I was now getting actual values over a 1 or 0. The values were correct so the integration was successful.

Testing an external instantiation of the ladder object required us to make sure the array we passed in was being used correctly. A quick check of the size of both ensured the programme was working correctly. Passing in values works identical to the previous tests so there was less of a need to do tests of the methods themselves.

### Bernard:
Last Friday I started writing the Integration tests while the others were running the unit tests. We took a Bottom-Up approach to the integration tests as this method lends itself well to Object-Orientated systems, which this java program is.  
I started at the "leaves" of the program, and wrote the test for both isLarger() and readInLadder(). 

I also made a “plus” version of this Integraton test so that it could use the RandomNumberGenerator to quickly carry out more tests.
I then moved on to write the test for both those functions being included in the ladder class.  
As I finished each test  I passed it to Cillian, who tested them after the unit tests were carried out.

With those Integration tests out of the way, the final Integration test was to see if the ladder class worked with the main method of the final program.  Seeing as the main method was already provided, I did not need to write a driver for this final test.

### Shaun:
Picking up where I finished last, I simplified the program flow chart down to a DD-path graph, and updated our prolog pathfinding program to use the newly named routes. Then writing a new stub for the purpose of testing the actual paths taken as the program executes. After running a few preliminary tests using the stub showed a few paths that I had missed when drawing the graphs out, so I was then able to update the graphs and the prolog fact base to correct this oversight. 

Next on the list to reproduce the prolog predicted paths by choosing appropriate values and make sure that the output is still correct.

### Filip:
I have made an Integration Testing diagram, which outlines the relationship between program modules:

![Integration Testing Diagram](http://i.imgur.com/5w2pAKb.png)

I have also worked on the slideshow for the project presentation by condensing all the work we have done into four main slides. They will cover material from ranging from test planning to project workload designation within the group. In order to cover all topics within the time constraint of the presentation, some of the slides will link to files/charts related to the topic being covered.

Finally, we will practice delivering the presentation on the 20/04/16 as well as ensuring that the laptop we are using has no connectivity issues with the projector.

