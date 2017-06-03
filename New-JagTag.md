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

**{}** - 
> Example: ``<br>
> Input: `%tag example `<br>
> Output: ``

**{}** - 
> Example: ``<br>
> Input: `%tag example `<br>
> Output: ``

**{}** - 
> Example: ``<br>
> Input: `%tag example `<br>
> Output: ``

**{}** - 
> Example: ``<br>
> Input: `%tag example `<br>
> Output: ``

**{}** - 
> Example: ``<br>
> Input: `%tag example `<br>
> Output: ``
