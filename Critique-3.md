Critique by: Samantha Andow

The grammar of your language that we used in class was a really nice, simple language.
It looks like it will develop nicely and it's good that you're already looking at the 
next step by looking at what your next features will be.

Like we talked about in class, as you start to think about the grammar for your recurrent
events, think about what seems to be the most natural way to express it. Like Michael talked
about, I think that having "Every Monday" and then "Every First Monday" is a good syntax
because they're similar. Additionally we talked about having an end date for the 
recurrent activity. It might be good to also have a keyword, like "until" in there so 
that it's clear that that's the end date. 

Similarly, it might also be good to have a start date for the recurrent events. Though,
you could just assume that the first event will be the next matching day after today.
This may become complicated because if I run the program at 11 am on Monday asking for
a recurrent event for the Mondays. If one option is 10 am and another option is at 1 pm,
would the 1 pm event be scheduled for today (because it's before 1 pm on Monday) while the
10 am option scheduled for the next Monday? It may be the right behavior, but just so
long as you think it all through.

One final question is more for the output than the grammar itself. Would the output just
be sorted chronologically or by some other measure? Then, what happens if there is no time
that works for the user? Is there an error message or an empty list?

Otherwise, I think the grammar and output ideas look really good. These comments are more 
nit-picky and have hopefully pointed out a couple of pitfalls to think about. 