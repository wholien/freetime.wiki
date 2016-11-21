###Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?###

I've been focusing on brevity - how many key strokes / how long does it take to input the commands so a user can get what they wanted? That seemed to be an emphasis and what my critique group has guided me to doing. I have tried it out on potential users. I asked them demo writing queries in the DSL and wanted their feedback on how "natural" it was and whether they'd use this daily. I also asked what they wanted to see in the output.

###What works well? What are you particularly pleased with?###

I am pleased with the speed. The language also seems to be very concise but without losing meaning.

###What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?###

At the moment, better error reporting. Right now, there is basically zero error reporting. If it can get to the point where the DSL can tell the user what part of the user input is wrong, then it would be easier to use. The implementation definitely has room to be simpler. There are many layers of abstraction at the moment and I am looking at things to cut. For example I have `token`s and `struct`s that wrap tokens and add more things and so forth. For a (still) fairly simple constraint satisfaction DSL, these layers probably aren't needed!

###Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?###

My evaluation plan from the beginning of the project focused on unit-testing and user-testing. For unit tests, assertions and golang tests have been useful! The main user-testing group I had was my critique group and they gave great suggestions! I have not made significant changes, except for when the unit tests are big and wrong. 

###Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?###

All my troubles have been implementation-related. I did get some language-design troubles, mostly focusing on how I should implement the IR and whatnot. However, those seem straight forward, if verbose/too abstracted at some points. I have not added enough features to see whether things play well together. There probably needs some change when those features are added.


###What's left to accomplish before the end of the project?###

Get the parser stuff to finally work! Still some errors and need to add recurrence queries!