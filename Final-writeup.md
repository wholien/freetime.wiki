##Introduction

Many people use calendar apps every day. Calendar apps are an important part of
their lives and they would be lost without it - I know I would be. It keeps
track of when I want to do work, when an important event will be, when my an
application deadline is, etc. Basically, my calendar is my life.

When I want to plan things, I look at my Google Calendar first. "Can I get coffee
with you at 3:30pm on Thursday?" "Well, let me look at my calendar first." This
interaction isn't out of the ordinary or weird - if you don't get coffee with
people, swap out the word coffee for anything - be it review sessions, hangouts,
dinner, Game of Thrones viewing parties, whatever. My point is, scheduling like
that between 2 (or more) people is very common and you've probably all had an
interaction like that.

For some people, this happens a lot! After your fourth or fifth time looking at
the calendar to plan one event (because the other person will never be available
for the first time you suggest, that's a law of some sort), you start to get
tired of looking at your calendar and communicating via IM or email to coordinate
when you should meet.

The reason this is tiring is because there are too many steps involved in this
seemingly "simple" task, and each step adds a burden on you.

To suggest a time, you have to open your calendar,
look at the next couple of days, check which white spaces in your calendar there
are, and whether those spaces of availability will be sufficient for what you want
to do.

A specific use case that got me started on this DSL specifically was scheduling
interviews. I'd applied to a few dozen companies, and had to spent a nontrivial
amount of time manually typing out my availability for the next few weeks and sending
them to recruiters. There was no easy way for me to just export my calendar and
distill all my hour-long free slots. Even if both of you were on Gmail, it's still
not the best idea to share your calendar with a total stranger in order to schedule
an interview. Initially I thought I could reuse same availability lists I've created
previously. However, I'd still have to double-check that with my current
schedule. If a few days have gone by since I'd made my old list, maybe some new
events were scheduled for Clinic, or my mentorship group, or my PLs work session,
so I'd have to essentially type the list out again.

I imagine this can have wider applications too - any kind of scheduling-intensive
occupation or person could use this to make their next book, e.g. tutors or barbers.

I planned my language revolving around 3 constraints: duration, hour-range, and
which dates to look at. For example, when planning interviews, the interviewer
would typically say something like "the interview will be hour-long, and we conduct
interviews on weekdays between 10am and 3pm PST."

Similarly, I worked as an English tutor in Shanghai, and the requests would be
similar, with duration, hour, and date ranges. This kind of format inspired the
basis of my DSL's syntax.

This is a good language for this domain because it has a simple constraint-satisfaction
DSL. Duration, what time of the day, and which days, are typically the three most
important attributes when people plan their appointments. As you will see, the
syntax is very simple but informational. The user inputs their constraints through
the DSL, and the program outputs time ranges for the dates queried that are available
and are as long or longer than the inputted duration.

##Language Design Details

As mentioned above, this language's computational model is a constraint-satisfaction
DSL. I designed this DSL around the three main constraints of duration, time of
the day, and dates, and I thought the easiest and most logical way for a user to
input all three together would be through typing.

The syntax itself is very easy. The DSL has a syntax of:

    `[duration] [hour range] [dates]`

I chose them in this order because I thought it logical in how I and other people
seem to communicate organization of things. It's often Event ABC that is going to
be X long, we want to make this work during some Y part of the day, preferably
taking place on any of the Z1-Zn days.

The program (or interpreter for the DSL) would then return the dates and their
associated hour ranges on the terminal (and in the future, as `.json` files, maybe).

Comparing this to how a user would achieve this in a vanilla general-purpose
language would be very complicated. The user would need to construct the query
to get their calendar information. This would involve inputting the dates and hour
ranges in some kind of acceptable format to query the calendar data store with,
then transform the queried response into something easily dealt with. THEN
the user would have to filter the information that was returned and then still,
possibly transform the data again so the free times can be presented in a desirable
way.

There are not strictly any data structures or control flows in my DSL. They exist
in the implementation of the DSL, but that will be detailed in the language
implementation section.

What the DSL does have is extensive error-handling! There are a few key areas
where errors can happen. Most of these errors are unrecoverable. For example,
the main areas are parsing user input, querying Google Calendar using the parsed
user input, and taking the Google Calendar response and printing it back to the
user. Things like parsing errors could be caused from user giving bad data, data
in the wrong format, too few arguments/constraints, etc. While I have abandoned
explicit tokenization (it was too much indirection and my DSL is not complex enough
to require it), I've adopted the idea to check everything to the finest granularity.
For example, when checking an hour range `1pm-5pm`, the parser first checks its
has a dash, then splits the string up into two, `1pm` and `5pm`, and individually
checks whether they were valid times and whether the ending time was later than
the starting time. I am confident enough where errors in the parsing section should
mostly (can never be 100% sure) user input error. And because the entire parsing
process is very split up, the errors returns and subsequently printed would be
pretty specific, i.e. "starting time is equal to or after ending time". This ensures
the user can change their input and how they should change it (or at least where
they should look).

For querying, if all data has been parsed correctly, the errors would be
client or server side errors, i.e. either a request failed to send or response
failed or some other similar thing. The querying functions would all print the
error messages receive and the program would fail, if there were any errors. There
are very few things the user can influence that would conceivably have an effect
in this section. However, the errors should be detailed enough to indicate where
the program conceivably failed.

There are similar procedures with printing errors in the printing part of the
DSL interpreter.

Overall, error handling and reporting is very nice because it is a common Go
convention to report results and possible errors (errors can be nil), then check
if the errors are nil --- if errors are not nil, log the error and kill the
program. This greatly simplifies the code, as well as gives the user information
about why things did not work.

The tool support definitely supports error checking and handling, as detailed above.
There is a readme file to help a user setup the environment, which mostly consists
of downloading dependencies (very easy with Go!) and getting client secrets for
the Google Calendar the user wanted to access.

Most other DSLs in this domain are actual calendar apps. For example, Google Calendar
has a "find a time" feature that works when the user has invited others to an
event. The user can "find a time" by looking at all the invitees' calendars at
the same time and picking the best time or the time with the least conflicts. However,
that cannot be used for personal things (when am I free to work out for an hour today?).
The "find a time" feature is also only worth doing if everyone is in the same
network/group on Gmail (so that everyone's main Google Calendar is default viewable
by the person trying to "find a time"). This means that if the invitees are not
part of the same group (i.e. if a Mudder invites a CMCer, their calendars are not
viewable by default), everyone needs to share their calendar. This is an extra step
and adds friction to really utilizing the "find a time" feature.

Google Calendar on mobile can do more personal things like "find a time" for certain
user "goals". However, it does not seem to be gaining a lot of traction. The
user needs to setup specific goals to take advantage of this feature, and setting
up a coffee with a friend does not seem like the best user of the "goal" option.
However, if this setup can work for you, then by all means. Regardless, my DSL
and its interpreter program work on the computer, where I suspect many people
do their planning. This mobile feature is not available on desktop, so people who
want similar features should us this DSL!

##Example Programs

###Example 1

Input: `1hour 9am-5pm 12/10`

In this scenario, there is already something on the calendar from 12pm to 3:30pm.
output: `12/10: {9am - 12pm}, {3:30pm - 5pm}

###Example 2

Input: `1hour 1pm-5pm Mondays 11/10-12/15`

In this example, we are trying to find a time between 1pm and 5pm that is free
for all Mondays! Thus, there is no date information preceding the list of time
ranges.
Output: `{1pm-2:15pm}, {3:50pm-4:55pm}`

##Language Implementation

After exploring different host languages, I chose to use the programming language
Go. I chose Go because it is a compiled language, has very robust but clean interfaces,
and Go was something I wanted to get better at. Since I'm relying on Google's APIs,
it seemed fitting I chose the language they developed. The added bonus is Go is
very easy to install, package manager, and create binaries from. This means that
this program should have minimal difficult running on different OS's, as long as
Go can be installed on the OS.

I decided this would be an external DSL. Primarily, my priority use cases did not
require an external application. It was purely for typing in an input and receiving
a readable output. Also, the syntax was different enough from Go code that it did
not make sense to force the syntax into some kind of internal DSL or API. I did
not want to change the syntax too much, either, so an external DSL is the obvious
choice.

It is hard to split the DSL implementation into front, middle, and back-ends. There
is no "real" middle-ware, and I can try to separate the functionalities into front
and back-end. The front-end takes in the user input and, using `main()`, runs
the program, passing appropriate data to the appropriate functions. The front-end
also includes the parsing components, which parses the user input and passes the
data back, where it will then be used to query the Google Calendar API. The back-end
is responsible for all things related to querying and setting up the Google Calendar
API clients. Then, the responses are passed back and used by the printing section
of the DSL implementation, which is also part of the front-end. I'd argue, though,
that this DSL program is not a front-end plus back-end web app where there is
a clear difference, so this grouping I just wrote should be viewed as an informal
guide and not a clear-cut organizational decision. For example, I grouped parsing
into front-end because it interacts with user input directly.

Speaking of parsing, the implementation actually has multiple layers of parsing.
As mentioned above in the error-handling section, functions that manage parsing try to check
the structure of the input, then and if this function does not error out, it splits
the string somehow and pass those parts to a second function that goes one level down,
where that second function will parse the split strings and perhaps continue passing
the inputs down until they are at their smallest form, e.g. date ranges are parsed
and passed into a function that checks the beginning and end of the date ranges
are real dates. This function splits each date into month and day, and passes them
down further to a function that will check the month is valid, and a function that
will check that the day is valid considering the month (e.g. no Feb.30th).

More specifically, the DSL takes in each space-delimited input as a string and
goes from there. Therefore, user input needs to have a certain order, e.g. duration
needs to be first and not second, or else the program will fail. The functions
that parse smaller and smaller chunks mostly use Go Standard Library string
functions and parsing functions to check validity of the inputs.

After parsing, the data is passed around the program in a few data structures.
These data structures are described in detail in `struct.go`, but here is an
overview. `Date` stores a date (month and day) in int form, `TimeRange` stored
a beginning and ending times in int form, and `QueryTimes` had all three major
constraints - time range, dates, and duration. `QueryTimes` is used to pass information
into the functions that do the actual querying of the Google Calendar API. Aside
from these custom data structures, the implementation liberally uses Go's built-in
containers like `map` and the Go Standard Library's `time.Time`, the latter of which
comes in extremely handy when computing differences between two times. On the whole,
the program tries to transform data in each step into the forms most convenient
for the functions in that step, be it `map` for quick access, or custom structs
for organization.

The computational model of this DSL is constraint-satisfaction. This comes into
play as soon as users decide what to input. These constraints are either immediately
applied and used in queries, or used on the responses from the Google Calendar API.
For example, after parsing the user input, the dates the user entered and the
hour range determine what to query. For example, if it's for `1pm-5pm` for
`12/10-12/15`, the program will query `1pm-5pm` for each day, so the response
space is limited to this time range on these given days. We use Google Calendar's
Freebusy API, which generates a list of times where the user is busy in a given
time range. Using this responses, we can quickly calculate the free time ranges
between `1pm` and `5pm`. Then, the program tests if any of these free time
ranges are as long or longer than the duration, and keep those that are.

A similar sequence of function calls is made for recurrence queries (`Mondays...`), where
the only difference is instead of collecting ALL free times that fit the constraint,
the program instead checks what time range is free for all days queried. Using the
second example program (see above) as an example, the program would first parse,
then loop through the date range and discard all dates that are not Mondays. Then,
the program queries the Google Calendar APIs and gets a response of busy times, just
like above. Since the goal is to find the same free slots on all Mondays in that
time range, the program simply loops through the list of free slots and finds the
intersection of the free time ranges of the current Monday with that of the next,
and so on. The free time range will inevitably shrink as more Mondays are being
accounted for, but hopefully the intersection of all Mondays can still year some
time range that is an hour long or longer.

##Evaluation

This DSL is very "DSL-y", in my view. The syntax expected of user input is far
different from what general-purpose Go code looks like. Because of its specialization,
this DSL is quite far from a general-purpose language. I do hope to add more commands,
such as adding events based on the free time, or deleting events, etc. However,
even with these hypothetical features, the DSL would still be very much planted
in the very specific domain of calendars and scheduling. In its current condition,
it does one thing and does it well! As an added plus, this DSL is not Turing complete.

I am particularly pleased with the ability to do recurrences in multiple forms,
such as `first Monday` (monthly) and `Mondays` (weekly). I am also pleased with
the different ways a user can express dates they want queried. For a single date,
something like `10/15` will do. If the user wanted to query three non-consecutive
days, the user can just input them as `10/15,10/16,10/19`. And of course, if it's
some consecutive date range, something of the form `10/01-10/30` works as well.
I like this flexibility because each of the three cases serve a different use case,
where each of the three can do things the other two cannot. I think this shows the
necessity of having all three options and why they are all acceptable date inputs.

Many things can be improved. Of them, I think the change that would most improve
user experience would be to make this DSL callable as a command line tool, where
the input is not entered after the program has started, but rather as args when
invoking the DSL. In this way, the user can quickly re-enter a previous query by
going through their terminal's history of past commands. Currently, because the
DSL program needs to be started first, and the actual DSL query entered after the
program prompts the user to do so, the terminal history does not contain the actual
query entered. If the user makes a mistake when entering the constraints, they will
either have to rewrite the query and risk different issues, or painstakingly scroll
up and copy what they entered last time, and fix it. That is very undesirable behavior.
This would especially be an issue for first-timers using this DSL, as they would
still be learning the syntax and learning how they can make queries. The best UX
would allow the ramp up time period to be as painless and frictionless as possible.
I would like new users to get used to the program and use it in their daily lives,
therefore, they need to find it easy to use and get value out of it. Thus, in addition
to good error reporting, it is desirable to make the DSL easily "restartable".

In addition, one feature I think would be interesting is to incorporate the ability
to add events to the DSL. How I have it mentally pictured is, after every query,
the program would write the results into a `.json` file. Each time range in the
results would have an index number. Afterwards, the user can call the DSL program
with an `add` argument and an index number that corresponds to the free time range that
the user would like to add their new event to. The difficulty here would be the
rapid complexity that would ensue when the user also wants to enter the event name,
invite others, setup alarms, etc. From the potential for feature-creep perspective,
it's probably easier just redirecting the user to the actual Google Calendar interface
in a browser.

According to my initial evaluation plan written at the beginning of the project, I wanted
to evaluate the project based on feature completeness. Based on the features listed
in that original evaluation plan, I have achieved all the features I set out to
do. Additionally, both my friends and my critique group (who helped me a lot!) agree
that the syntax is both simple enough to not have to spend too much time learning,
and expressive enough to do most queries. A few of the users thought perhaps adding
an ability to add time buffers would be useful. Time buffers would be 5 or 10 minutes
tacked onto the beginning and/or the end of the duration of the event to account
for possible travel time, especially in the event that this time slot is right between
two busy time ranges.



