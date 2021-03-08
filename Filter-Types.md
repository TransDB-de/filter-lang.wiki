# Types

When defining your language, you can use following filter types, to do so.

Note: All inverted filters can also be defined with the "negationSuffix" field.

## text

A case-insensitive text comparison. The entire value provided after the filter has to match, for a match to occur.
When multiple values are provided, one has to match.

Has an inverted form: "text-not", where a match occurs, if the value did not match, or none of the values matched.

## include

Inclusion check. Checks if the field provided after the filter exists, and is not "null".

You should provide a mapping with this filter, to constrain possible inputs, allow for auto-completion, and support nested fields.

Has an inverted form: "include-not".

## boolean

Boolean `true` check. Checks if provided field has the value `true`.

You should provide a mapping with this filter, to constrain possible inputs, allow for auto-completion, and support nested fields.

Has an inverted form: "boolean-not".

## array-contains

Checks if an array (or one of multiple arrays, if more than one field was provided) contains the provided value, or all provided values.

Has an inverted form: "array-contains-not".

## date-compare

Converts a date to a timestamp, and compares it to a timestamp in the database.

Has the forms:

`date-compare`: match day
`date-compare-before`: match before date
`date-compare-after`: match after date

Which can all be defined at once with the "suffixes" array in that order.

## number

Matches or compares a number.

Has the forms:

`number`
`number-smaller`
`number-larger`

Which can all be defined at once with the "suffixes" array in that order.

Also has the inverted form:

`number-not`

## location

Limits the results to a radius (provided in km) around a location.

Requires additional server side set-up. The optional "location" parameter must be provided to the compile function for this filter to work.
A location index is also highly recommended.

## wildcard

Explicit wildcard. (everything that is not a filter, is a wildcard by default)
Mostly useful for inverted wildcards.

Has an inverted form: "wildcard-not".
