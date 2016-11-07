# Language design and implementation overview

## Language design

A user will run this DSL as an eternal DSL and input their parameters through a terminal interface through text. The computational model of this DSL is constraint satisfaction. Currently, I am trying to parse the user input to construct the Google Calendar API request. The Google Calendar API only requires a "timeMin" and a "timeMax", and my current goals of parsing that is quite simple - make a separate Google Calendar API call for each date provided, with the timeMin being that day's starting hour/min time (user-provided) and the timeMax being that day's ending hour/min time. The only need of a data structure is probably what I do with the response from the API. At the moment I'm just going to store them into a list, which the DSL will then query to provide times. There aren't any control flows that the user knows about at the moment or can control (at the moment). The DSL requires text input. The input are mostly numbers and keywords. The numbers signify either units of time or dates, and the keywords serve to separate the different numbers and are there to be cues for the user. The program will output a list of times, one per line. There will be an option to return them in a JSON format. Things that can go wrong include: bad input from the user (either bad syntax or inputs are not chronological i.e. start time is after end time, or the Google Calendar API failed). The program will prompt the user with an error message at the terminal and suggest to the user to either try again, or wait and try later if the issue is not because of user input. The DSL does not provide any tool support except for error checking at this time.

The only other DSLs that exist are traditional visual calendars such as Google Calendar itself or physical calendars. They are very nice as general-purpose calendars, but for this specific use case, they are not the most efficient tool. The problem I am solving is that of efficiency - obviously you can list out all your free time if you look at the calendar long enough. However, how much time do you really want to spend looking at it? The tool will give that time instantly, and that is what you should want!

## Example computations

#1: Run with `1hour 1pm 5pm 11/5 11/10` will cause the language to form a minTime (1pm) and maxTime (5pm) for each of the 6 days in the range of 11/5 - 11/10. The DSL will then query the min and max time for all 6 days, scan through the returned JSON file (a list of "busy" times - times that are not free), and return a list of times in those 6 days between 1pm and 5pm that has a length >= 1 hour.

## Language implementation

I decided this would be an external language because of its use-case. I envisioned it to be part of my workflow in the terminal. The syntax flexibility from an external language also helps!

I am currently using Go. I chose this because 1) it is a very simple language, 2) it has a standard parsing library, 3) it is very easy to deal with JSON objects (returned information from the API requests) and interfaces nicely with the Google Calendar API, complete with example code and libraries.

Currently there are not *many* significant language designs. It is really a matter of what I want to allow and have cases for versus what I think is unnecessary and thus the DSL will view it as an error.

The architecture of the DSL encompasses the parsing, the intermediate representation, the API request and response, and the result generation component. The parsing and IR are self-explanatory. The API request and response component is responsible for sending and receiving the Google Calendar API requests. The result generation component will look over the API response and produce actual free times that further fit the user-provided constraints.