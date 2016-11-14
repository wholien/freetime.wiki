# Design notebook entry

## Last week's critique

The critique definitely helped me to think about what the best grammar is.
I will definitely keep the grammar to a minimum.

I think my code structure will be more apparent over the days - even I'm not
sure :D.

I am not thinking about giving dates as lists (as Michael suggested). Later on,
perhaps a date range qualified by which weekday is preferred would be nice. That
would definitely cut down on repeated actions.

## Description
This week I mostly worked on the parser, scanners, and integrating the
Google API into the design. It isn't quite at where I can just show off
and get people to test, but it is getting there.

Primarily what still needs to be done are:
1. Incorporate today's comments into the DSL
2. Make the scanner and parser communicate better (read: correctly)
3. Send correct Google API calls 

`2hour 1pm 5pm 11/5 1/10`

returns:
[{11/5: 2pm-3pm, 4pm-5pm}, ...]

`1hour 1pm 5pm Mondays 12/3`

return:
{[2pm-3pm, 3:30pm-5pm]}


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**



**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
