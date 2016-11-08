# Design notebook entry

## Last week's critique

I really liked Samantha's point about what choices the DSL allows the users to make. At the most
primitive, the choices the users can make are only about time: duration, hours, and days. As I
look to add more elements to the DSL, such as extra syntactic sugar (`1 hour 1pm 5pm 11/5 11/10`
vs `1 hour between 1pm and 5pm, from 11/5 to 11/10...`), or add new features like recurrence and
Google Map-related elements once the basic prototype starts working, keeping in mind the "choice"
aspect of the DSL will be very important!

## Description

I have been mostly reading about lexing and parsing in Go, as well as the thinking
about how I want to represent the inputs. I've added preliminary possible tokens,
and I hope to get onto the lexing and parsing parts this week so that I will have
a prototype this weekend. The Google Calendar API side of things do not seem that
difficult, as I will just need to iterate over the dates provides and create json
requests (easy to do in Go - part of the reason I chose it).

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

There are no pressing issues for my project except for execution. Once I start
the implementation, I'm sure there will be more issues and design-related questions
that come up.

I am evaluating the design currently as "easy-of-use" and "simplicity". The first
and second are related, as I want the users to input as few keystrokes as possible
to get their desired results (list of free times). That means at the moment, I am
leaving behind syntactic sugar tokens such as `between` and `from`.

**What questions do you have for your critique partners? How can they best help
you?**

What features do you really want to see? There are a lot of things I can do, and I
almost feel as if my DSL is a bit on the "boring" side. However, this might be a
premature question seeing as I do not yet have a working prototype. The answers to
this question, however, would give me a better idea of what the potential "market"
would be, and how I should prioritize my efforts.

**Time**

I did around 4 hours this week. This will go up this coming week because I need to
finish the prototype
