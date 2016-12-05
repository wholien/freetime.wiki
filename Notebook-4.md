# Design notebook entry

## Last week's critique

This week I've been busy doing implementation, and cranking things up so that I can have all the features I want done by 12/9 11:59pm midnight (basic query, recurrent, maybe more? :D).

I'm really glad Michael liked my approach. I'm considering having the commas optional, but at the moment they're still mandatory. If I finish everything I want to finish, I'll come back and see whether I can make them optional. The big obstacle to that is I'm breaking the user's input into space-delimited strings. The commas and dashes work because `10/05,10/07,10/08` can be treated as one string. I also use the space-delimited-ness to parse different input, for example a single query would be `1hour 1pm-5pm 10/05-11/10`, which initially parses into 3 strings. Contrast this with `1hour 1pm-5pm Mondays 10/05-10/10`, which is 4 strings. Conveniently, these two different inputs have very different requirements, where the first is simply about finding an hour-long spot, but the latter is finding a recurrent hour-long spot. For more examples, see [here](https://github.com/wholien/freetime/blob/master/examples.md).

## Description

This week I've mostly been implementing `freetime` and refining some grammar stuff (see `examples.md`, linked in section above). Implementation is not done yet but I am getting closer by the day. I've also been thinking about what "extra" things I want to be in this project by Friday night and I've been cutting things and thinking about changing the experience so certain things fit. For example, the Google Maps travel-time idea probably is not "needed", though it would be a cool idea. In contrast, I feel the ability for my DSL to be able to add things to the Google Calendar would be invaluable. To this last point, I think something where an initial run would produce free times with an index or key, and the user can add events using that key to take a time. I will have to refine this a bit as I have not started implementing this specific thing yet.

I have also paused/given up on tokenizing the input. Though it is good practice, it is producing an unnecessary abstraction in the middle of the program. Perhaps I will add it back later.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Implementation is the most pressing issue! I do not need to make any design decisions except decide on what "other" features I want in this DSL, other than adding events. A key thing for me is to be able to communicate the queried free time results to the user. An initial print to the terminal is a good start, but I think perhaps I can express them in a table. In this scenario, the program would always save the newest `freetime` query somewhere, and if the user inputs "show" then the free times will be printed line by line, with an index. This index can be used to add events into that time slot. The free time might print something like this:

    -------------------------------------------------
    | index |      start        |        end        |
    -------------------------------------------------
    |   0   |2016-12-05 13:15:00|2016-12-05 14:30:00|
    -------------------------------------------------
    |   1   |2016-12-05 16:15:00|2016-12-05 17:30:00|
    -------------------------------------------------  

**What questions do you have for your critique partners? How can they best help
you?**

What features besides adding events would be nice to have? Especially if the last freetime results are persistent.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

15 hours
