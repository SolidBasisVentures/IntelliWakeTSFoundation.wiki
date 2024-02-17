The basic premise of these functions is that you can provide any format you like as an input (Javascript Date object, date string (MM/DD/YYYY, YYYY-MM-DD), date/time string, time string, ISO date time string (in a variety of flavors)) and it can parse, manipulate, compare and format them.

There are lots of date/time packages available, so why add these functions here?

The simple answer is that those packages that we used before either are no longer maintained, operated in old javascript paradigms that mutated the base object, or when we tried to switch to another package were missing some key feature we needed for some app that we had to code around.  Eventually, it was easier to take those code arounds and just build out the rest, so that's what we did!

Functions that apply to dates only (no times) are here: [[Date Management Functions]]

Functions that apply to date/times (including timezones) are here: [[Date-Time Management Functions]]

Functions that apply to times only (no dates) are here: [[Time Management Functions]]

Advanced functions are found here: [[Advanced Date-Time Management]]


