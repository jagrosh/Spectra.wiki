Several parts of Spectra utilize JagTag notation, such as tags, welcome messages, and leave messages. JagTag is a text-processing language that can be customized for different applications. For full documentation on the JagTag java library, check out the [repository](https://github.com/jagrosh/JagTag). Please check out the documentation on methods available in Spectra here, as well as the [examples](JagTag#examples) below!

## Arguments
Arguments deal with input that is provided when the jagtag code is run. For example, when using a tag, users can provide input to the tag (after the name) and this input is provided as arguments.<br><br>

**{args}** - Any additional text that is passed in
> Example: `You said "{args}".`<br>
> Input: `%tag example I am a potato`<br>
> Output: `You said "I am a potato"`

**{argslen}** - The number of arguments provided (split on any whitespace)
> Example: `You said {argslen} words`<br>
> Input: `%tag example This is a cool tag`<br>
> Output: `You said 5 words`

**{arg:NUMBER}** - Returns the numbered argument. This is zero-based indexing, so the first argument is `{arg:0}`. If the number provided is higher than the total number of arguments, it is taken modulus the number of arguments so it will always be valid.
> Example: `Your 3rd word was: {arg:2}`<br>
> Input: `%tag example I said some words`<br>
> Output: `Your 3rd word was: some`
<br><br>

## Functional
Functional methods deal with conditional statements, mathematics, and random numbers<br><br>

**{note:TEXT}** - Comment that gets removed at runtime
> Example: `{note:This is a cool tag} Hi there!`<br>
> Input: `%tag example`<br>
> Output: `Hi there!`

**{choose:OPTION 1|OPTION 2|OPTION 3...}** - Chooses randomly between several options. At least one item must be included.
> Example: `It's going to be {choose:sunny|rainy|stormy} today`<br>
> Input: `%tag example`<br>
> Output: `It's going to be rainy today`

**{range:NUMBER|NUMBER}** - Picks a random number in the provided range. This is inclusive for the lower number and exclusive for the higher number. For example, `{range:3|7}` can return 3, 4, 5, or 6
> Example: `There is a {range:0|101}% chance of this`<br>
> Input: `%tag example`<br>
> Output: `There is a 57% chance of this`

**{if:ITEM|CONDITIONAL|ITEM|then:TEXT|else:TEXT}** - Compares two items. If both items are numbers, they are compared using their values.<br>

| Comparator | Text | Number
| --- | --- | ---
| = | Exact same text | Exact same value
| < | Alphabetical comparison | Numeric comparison
| > | Alphabetical comparison | Numeric comparison
| ~ | Case-insensitive text | Approximate same value (2 decimal places)
| ? | Regex matching | N/A
> Example: `{if:this|?|th.*|then:The word starts with th|else:The word doesn't}`<br>
> Input: `%tag example`<br>
> Output: `The word starts with th`

**{math:NUMBER|EXPRESSION|NUMBER|EXPRESSION|NUMBER...}** - Evaluates mathematics. Available expressions are `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division), `%` (modulus), `^` (exponentiation)
> Example: `There are {math:60|*|60|*|24} seconds in a day`<br>
> Input: `%tag example`<br>
> Output: `There are 86400 seconds in a day`

**{abs:NUMBER}** - Takes the absolute value of a number
> Example: `Absolute value of -6 is {abs:-6}`<br>
> Input: `%tag example`<br>
> Output: `Absolute value of -6 is 6`

**{floor:NUMBER}** - Rounds a number down
> Example: `Floor of 8.3 is {floor:8.3}`<br>
> Input: `%tag example`<br>
> Output: `Floor of 8.3 is 8`

**{ceil:NUMBER}** - Rounds a number up
> Example: `Ceiling of 4.1 is {ceil:4.1}`<br>
> Input: `%tag example`<br>
> Output: `Ceiling of 4.1 is 5`

**{round:NUMBER}** - Rounds a number up or down based on the decimal value
> Example: `5.6 rounded is {round:5.6}`<br>
> Input: `%tag example`<br>
> Output: `5.6 rounded is 6`

**{sin:NUMBER}** - Takes sine of radian value
> Example: `Sine of 1.1 is {sin:1.1}`<br>
> Input: `%tag example`<br>
> Output: `Sine of 1.1 is 0.89120736006`

**{cos:NUMBER}** - Takes cosine of radian value
> Example: `Cosine of 1.1 is {cos:1.1}`<br>
> Input: `%tag example`<br>
> Output: `Cosine of 1.1 is 0.45359612142`

**{tan:NUMBER}** - Takes tangent of radian value
> Example: `Tangent of 1.1 is {tan:1.1}`<br>
> Input: `%tag example`<br>
> Output: `Tangent of 1.1 is 1.96475965725`

**{base:NUMBER|OLD BASE|NEW BASE}** - Converts a number from one base to another base
> Example: `6 in binary is {base:6|10|2}`<br>
> Input: `%tag example`<br>
> Output: `6 in binary is 110`

## Strings
String methods are used for text manipulation

**{lower:TEXT}** - Makes a string all lowercase
> Example: `{lower:wHOA thErE!}`<br>
> Input: `%tag example`<br>
> Output: `whoa there!`

**{upper:TEXT}** - Makes a string all uppercase
> Example: `{upper:wHOA thErE!}`<br>
> Input: `%tag example`<br>
> Output: `WHOA THERE!`

**{length:TEXT}** - Returns the length of a string
> Example: `"Hello" is {length:Hello} characters long`<br>
> Input: `%tag example`<br>
> Output: `"Hello" is 5 characters long`

**{url:TEXT}** - Converts a string to standard URL UTF-8 encoding
> Example: `http://lmgtfy.com/?q={url:Discord Bots}`<br>
> Input: `%tag example`<br>
> Output: `http://lmgtfy.com/?q=Discord+Bots`

**{replace:TEXT|with:TEXT|in:TEXT}** - Replaces some text with other text in the provided text
> Example: `{replace:hello|with:goodbye|in:Oh, hello! I say hello a lot!}`<br>
> Input: `%tag example`<br>
> Output: `Oh, goodbye! I say goodbye a lot!`

**{replaceregex:REGEX|with:TEXT|in:TEXT}** - Replaces text matching a regex with other text in the provided text
> Example: `{replaceregex:\d|with:#|in:I have 5 cats and 23 shirts}`<br>
> Input: `%tag example`<br>
> Output: `I have # cats and ## shirts`

**{substring:NUMBER|NUMBER|TEXT}** - Takes a substring of a provided string. Numbers can be negative to work backwards from the end of a string. Like `range:`, lower number is inclusive and higher number is exclusive.
> Example: `{substring:3|5|My Cool Text}`<br>
> Input: `%tag example`<br>
> Output: `Co`

**{oneline:TEXT}** - Condenses all whitespace (including newlines) to simple spaces
> Example: `Whoa ​ ​ ​ ​ this is ​ ​ ​ ​ ​ a lot of space`<br>
> Input: `%tag example`<br>
> Output: `Whoa this is a lot of space`

**{hash:TEXT}** - Returns a hash code for the provided text. This often, but not completely unique
> Example: `Your hash is: {hash:my text here}`<br>
> Input: `%tag example`<br>
> Output: `Your hash is: -292243057`

## Stuff
Descrip

**{}** - 
> Example: ``<br>
> Input: `%tag example`<br>
> Output: ``