# Design notebook entry

## Last week's critique

Sam's critique focused on the grammar of the DSL. During the demo
we'd discussed how users should be able to express recurrences, and their
opinions definitely help me choose the more "natural" one: `Every [cardinal#] Monday`.
I will also think about putting in a start and end date - they make the query more precise,
which is what I want. The complication Sam mentioned is definitely valid and minimizing
that issue would be great for usability!

Regarding Sam's question about output, right now my output is chronological. If it's a
date range between Monday and Friday, it will show the Monday free time first, then
Tuesday, then Wednesday, etc. When there are no time available, I will send print/output
an "error" message that tells the user that they don't have any free times that fit
their criteria.

## Description

This week I primarily have been debugging the parser and thinking about the
syntax for currently supported things. I have been delaying recurrence, but
hopefully I will get on that this week. An example of what I've been thinking
about is how I want to do individual days. At the moment, ranges are expressed
like `11/21-11/30`, and recurrences are going to be expressed as `Every Monday`
or thereabouts. What if the user just wants to know the free time in this criteria
for this Monday, Wednesday, and Friday? Is it better to write `11/21, 11/23, 11/25`,
or `11/21 11/23 11/25`? I'm leaning towards the first but I'd be interested if
anyone has any other opinions.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I don't have that many pressing issues. As with last week, most of my issues are
with my implementation. Mainly, they are finishing up the current features and 
deciding which other feature to look at. For finishing current features, improving
how it links up with the Google Calendar API would be great.

**What questions do you have for your critique partners? How can they best help
you?**

As per above, what if the user just wants to know the free time in this criteria
for this Monday, Wednesday, and Friday? Is it better to write `11/21, 11/23, 11/25`,
or `11/21 11/23 11/25`? I'm leaning towards the first but I'd be interested if
anyone has other ideas or opinions.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I only spent 4 hours on the project this week :( I had a play on Saturday and rehearsing
took over a lot of my free time (maybe should've used this to schedule?).