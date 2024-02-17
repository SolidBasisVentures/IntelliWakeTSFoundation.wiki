# IntelliWakeTSFoundation
IntelliwakeTSFoundation, short for the IntelliWake TypeScript Foundation Library provides multiple helper functions that are not present in vanilla JavaScript.

## Date and Date/Time helper functions
The basic premise of the date/time functions is that you can provide any format you like as an input (Javascript Date object, date string (MM/DD/YYYY, YYYY-MM-DD), date/time string, time string, ISO date time string (in a variety of flavors)) and it can parse, manipulate, compare and format them.

Common Examples:
```
DateOnly('01/01/2000', {years: 1, quarters: 2, weeks: 2, days: 2, week: 'EndOf', formatLocale: true})
```
Result: 7/21/2001

```
DateFormat('LocalDoWTime', '2000-01-01T21:00:00.000Z')
```
Results in: 'Sa, 1/1/2000 4:00 pm' (If you're in the Eastern Time Zone)

Other functions exist for handling day of week, comparisons, durations, etc.

[[Date-Time Functions Overview]]

## Sort helper functions
Javascript has an `array.sort()` function.  But, it's implementation is inconsistent (comparison by subtraction for numbers, trying to get strings to sort case-insensitive, comparing dates and/or times, binaries, etc.).  And then, if you want to sort by multiple conditions, the syntax is complicated to the point where it may not be obvious what the intent of the original developer was.

The idea behind this implementation is to handle sorts in a consistent way and vastly simplify the process of stacked sorting.

[[Sort Functions]]
