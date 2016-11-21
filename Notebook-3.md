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
