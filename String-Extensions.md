## String Extensions

Here is the list of String functions/subs under the namespace of StringExts, module Extensions, from Extensification.. Select a function/sub:

| Function/Sub                                                                              | Description |
|:------------------------------------------------------------------------------------------|:------------|
| [[ReplaceLastOccurrence\|ReplaceLastOccurrence String]]                                   | Replaces last occurrence of a text in source string with the replacement
| [[AllIndexesOf\|AllIndexesOf String]]                                                     | Get all indexes of a value in string
| [[Truncate\|Truncate String]]                                                             | Truncates the string if the string is larger than the threshold, otherwise, returns an unchanged string
| [[FormatString\|FormatString String]]                                                     | Formats the string
| [[RemoveSpacesFromBeginning\|RemoveSpacesFromBeginning String]]                           | Removes spaces from the beginning of the string
| [[ReplaceAll\|ReplaceAll String]]                                                         | Replaces all the instances of strings with a string
| [[ReplaceAllRange\|ReplaceAllRange String]]                                               | Replaces all the instances of strings with a range of strings
| [[ShiftLetters\|ShiftLetters String]]                                                     | Shifts letters in a string either backwards or forward.
| [[GetAsciiCodes\|GetAsciiCodes String]]                                                   | Gets list of ASCII codes from a string
| [[GetAsciiCode\|GetAsciiCode String]]                                                     | Gets an ASCII code for a character
| [[RemoveLetter\|RemoveLetter String]]                                                     | Removes a letter from a string
| [[RemoveLettersRange\|RemoveLettersRange String]]                                         | Removes a range of letters from a string
| [[GetListOfRepeatedLetters\|GetListOfRepeatedLetters String]]                             | Gets the list of repeated letters
| [[ContainsAnyOf\|ContainsAnyOf String]]                                                   | Checks to see if the string contains any of the target strings.
| [[ContainsAllOf\|ContainsAllOf String]]                                                   | Checks to see if the string contains all of the target strings.
| [[StartsWithAnyOf\|StartsWithAnyOf String]]                                               | Checks to see if the string starts with any of the target strings.
| [[StartsWithAllOf\|StartsWithAllOf String]]                                               | Checks to see if the string starts with all of the target strings.
| [[EndsWithAnyOf\|EndsWithAnyOf String]]                                                   | Checks to see if the string ends with any of the target strings.
| [[EndsWithAllOf\|EndsWithAllOf String]]                                                   | Checks to see if the string ends with all of the target strings.
| [[ConvertVTSequences\|ConvertVTSequences String]]                                         | Converts all of the VT sequence numbers enclosed in &lt; and &gt; marks to their appropriate VT sequence. For example, &lt;38;5;5&gt; will be converted to ChrW(&amp;H1B)[38;5;5m. Note that if you write spaces between &lt; and &gt; marks, it will not parse it.
| [[Reverse\|Reverse String]]                                                               | Reverses the order of characters in a string
| [[Repeat\|Repeat String]]                                                                 | Repeats a string 'n' times
| [[RemoveNullsOrWhitespacesAtTheEnd\|RemoveNullsOrWhitespacesAtTheEnd String]]             | Removes null characters or whitespaces at the end of the string
| [[RemoveNullsOrWhitespacesAtTheBeginning\|RemoveNullsOrWhitespacesAtTheBeginning String]] | Removes null characters or whitespaces at the beginning of the string
| [[Substring\|Substring String]]                                                           | Retrieves a substring
| [[LRP\|LRP String]]                                                                       | Gets how many times does the program need to step n times on the string until it reaches the end of string.
| [[EncloseByDoubleQuotes\|EncloseByDoubleQuotes String]]                                   | Encloses a string by double quotations
| [[ReleaseDoubleQuotes\|ReleaseDoubleQuotes String]]                                       | Releases a string from double quotations
| [[SplitNewLines\|SplitNewLines String]]                                                   | Splits a string with new line (common)
| [[SplitNewLinesCr\|SplitNewLinesCr String]]                                               | Variant of SplitNewLines with the exception of splitting vbCr

.NET Framework 4.5+ exclusive functions

| Function/Sub                  | Description |
|:------------------------------|:------------|
| [[Evaluate\|Evaluate String]] | Evaluates a string