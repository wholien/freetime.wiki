Critique by: Michael Sheely

I think your plan for keeping the syntactic sugar to a minimum at the beginning is good.

As we discussed in class on Monday, it would likely get repetitive for a user very quickly if they had to type the work "between" for each time slot they need to query.  We seemed to think that the user should at least have the **option** to omit the filler word.  But if it's only going to be optional, even in the final version, I agree that it makes sense to implement just the plain version without any syntactic sugar for now.

I took a look at your `token.go` file, but not being familiar with go parsers, I wasn't quite sure exactly what the structure would be.  I presume that it will make a bit more sense once there is some documentation or a more complete parser, but for now it seems like perhaps the standard boiler plate code that would accompany a parser in a particular language.  I think I will also just be parsing strings, so perhaps I can learn a thing or two from your implementation.

In terms of other features I think it would be nice if I could provide a list of days rather than a range if the time period is the same.  That is, if I wanted to find an hour between 1 and 5 pm next week I could do:
```
1hour 1pm 5pm 11/14 11/18
```
While, if I was only interested in the MWF days it seems that I would currently have to do:
```
1hour 1pm 5pm 11/14
1hour 1pm 5pm 11/16
1hour 1pm 5pm 11/18
```
But it would be nice if there was a way I could provide a list of days for which the same constraints are applied, like so:
```
1hour 1pm 5pm 11/14,11/16,11/18
```.
