# Project plan

## Language evaluation

My language will be evaluated based on how complete the features are. These features will include the ability to parse and store user input, query the Google Calendar API, and return the correct output. Each component will have its own associated tests to test that these different modules are correct. Then as a whole, test that they work well together and the entire language works as it should, as in it returns the correct values.

I will also try to get my friends to use this and see how they feel about the syntax. I might incorporate their feedback, but I do not want to base the language solely on their usage patterns.

## Implementation plan

I've mostly settled on the language (most likely Go). The first step is to finalize the parser and IR, which I want to finish by Monday, 11/7. I think the Google Calendar API component will be trivial once the IR is finalized, and the return values should be easier as well. There should be a minimal version done by 11/13 (coinciding with the Milestones) - this should support all non-recurrence events. By November 20, I want to have done some kind of support for recurrences. By December 9, everything should be done, including recurrences. If I have time, in the last week I want to add support for adding events. This is definitely a stretch goal.


## Contingency plan

I anticipate having problems with the step between parser and querying the Google Calendar. What kind of syntax the language will support and subsequently how the parsed information is stored will affect how easy it is to do the query. I anticipate this to be especially hard with the recurrence events (when am I free every first Monday or Wednesday between 1pm and 5pm). I will work through by a careful initial planning, but I anticipate that my first or second design will not be the optimal one. If after a couple redesigns it still doesn't look good, I will ask for help in this area, from classmates and from Prof. Ben.

