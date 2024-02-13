# IntelliWakeTSFoundation
IntelliwakeTSFoundation, short for the IntelliWake TypeScript Foundation Library provides multiple helper functions that are not present in vanilla JavaScript.

## Date and Date/Time helper functions
There are lots of date/time packages available, so why add those functions here?
The simple answer is that those packages that we used before either are no longer maintained, operated in old javascript paradigms that mutated the base object, or when we tried to switch to another package were missing some key feature we needed for some app that we had to code around.
Eventually, it was easier to take those code arounds and just build out the rest, so that's what we did!

The basic premise of these functions is that you can provide any format you like as an input (Javascript Date object, date string (MM/DD/YYYY, YYYY-MM-DD), date/time string, time string, ISO date time string (in a variety of flavors)) and it can parse, manipulate and format them.

[[Date Management Functions]]

[[Date-Time Management Functions]]

## Sort helper functions
Javascript has an `array.sort()` function.  But, it's implementation is inconsistent (comparison by subtraction for numbers, trying to get strings to sort case-insensitive, comparing dates and/or times, binaries, etc.).  And then, if you want to sort by multiple conditions, the syntax is complicated to the point where it may not be obvious what the intent of the original developer was.

The idea behind this implementation is to handle sorts in a consistent way and vastly simplify the process of stacked sorting.

[[Sort Functions]]
