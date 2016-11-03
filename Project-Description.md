# Project description

## Motivation

This project is useful and interesting because it is something I've run into a couple times, and I do not think I am alone in the situation. Calendar apps are great, but they do not easily show you when you are free for activities. When you need to plan a meeting or an event, it becomes your responsibility to go through your calendar to find 1) when you are free, and 2) if any of those times fit the length of the proposed event. This is extremely tedious if you are constantly planning things. I thought, "what if the computer could just tell me instantly?" And that became the inspiration for this DSL. 

A DSL is appropriate because of how I want to address the constraints. It makes sense to me to make it a language itself, something akin to SQL but for your calendar!

## Language domain

The domain addresses event planning. The domain is useful because almost everyone uses calendars to plan their day, and it is nice to not have to spend time thinking about when things can be done. Instead, with this DSL, hopefully it can just tell you the free times you have, and you can then use that to plan your day and new events! The other DSLs are visual calendars themselves. Calendars are great to show you temporal data, but no calendar (as far as I know) shows you what I want: when am I free for an activity that is doing to take y minutes. I have to comb through the calendar and find them myself. The thought I've had is to use this DSL or its underlying principles to create a Chrome plugin that can highlight times where you at are and overlay / highlight them on your calendar itself! Then it's a visual cue instead of lists of text. This might be better for some people if they like to visual their days.

## Language design

The language design constructs constraints based on English but it will avoid being AppleScript.

A program in my language is an instance of a query, like querying `1 hour 1pm 5pm 11/05 11/10` (when am I free for 1 hour from 1pm to 5pm, from 11/05 to 11/10). When the program runs, the program will return free times that fit those constraints. The program will take constraints as inputs, such as how long the event is, what time of the day, date range, time zone, etc. The program should output a list of times, and possibly in json format so that it can be used elsewhere.

Errors that could happen are syntax errors on the input causing the program to not parse correctly. If the parsing fails, I could return some kind of error. As I get closer to the finished product, I think the errors should be as specific as possible (like those of Rust's hopefully - might be too high of a bar though). Other errors could be that there are no times fitting the constraint given by the user. In that case, the returning value/error should be pretty simple and obvious. 

