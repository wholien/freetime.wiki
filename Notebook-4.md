# Design notebook entry

## Last week's critique

This week I've been busy doing implementation, and cranking things up so that I can have all the features I want done by 12/9 11:59pm midnight (basic query, recurrent, maybe more? :D).

I'm really glad Michael liked my approach. I'm considering having the commas optional, but at the moment they're still mandatory. If I finish everything I want to finish, I'll come back and see whether I can make them optional. The big obstacle to that is I'm breaking the user's input into space-delimited strings. The commas and dashes work because `10/05,10/07,10/08` can be treated as one string. I also use the space-delimited-ness to parse different input, for example a single query would be `1hour 1pm-5pm 10/05-11/10`, which initially parses into 3 strings. Contrast this with `1hour 1pm-5pm Mondays 10/05-10/10`, which is 4 strings. Conveniently, these two different inputs have very different requirements, where the first is simply about finding an hour-long spot, but the latter is finding a recurrent hour-long spot. For more examples, see [here](https://github.com/wholien/freetime/blob/master/examples.md).

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
