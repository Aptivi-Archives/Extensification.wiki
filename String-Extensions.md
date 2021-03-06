## String Extensions

Here is the list of String functions/subs under the namespace of StringExts, module Extensions. Select a function/sub:

| Function/Sub                           | Description |
|:---------------------------------------|:------|
| ReplaceLastOccurrence                  | Replaces last occurrence of a text in source string with the replacement
| AllIndexesOf                           | Get all indexes of a value in string
| Truncate                               | Truncates the string if the string is larger than the threshold, otherwise, returns an unchanged string
| FormatString                           | Formats the string
| RemoveSpacesFromBeginning              | Removes spaces from the beginning of the string
| ReplaceAll                             | Replaces all the instances of strings with a string
| ShiftLetters                           | Shifts letters in a string either backwards or forward.
| GetAsciiCodes                          | Gets list of ASCII codes from a string
| GetAsciiCode                           | Gets an ASCII code for a character
| RemoveLetter                           | Removes a letter from a string
| RemoveLettersRange                     | Removes a range of letters from a string
| GetListOfRepeatedLetters               | Gets the list of repeated letters
| ContainsAnyOf                          | Checks to see if the string contains any of the target strings.
| ContainsAllOf                          | Checks to see if the string contains all of the target strings.
| ConvertVTSequences                     | Converts all of the VT sequence numbers enclosed in &lt; and &gt; marks to their appropriate VT sequence. For example, &lt;38;5;5&gt; will be converted to ChrW(&amp;H1B)[38;5;5m. Note that if you write spaces between &lt; and &gt; marks, it will not parse it.
| Reverse                                | Reverses the order of characters in a string
| Repeat                                 | Repeats a string 'n' times
| RemoveNullsOrWhitespacesAtTheEnd       | Removes null characters or whitespaces at the end of the string
| RemoveNullsOrWhitespacesAtTheBeginning | Removes null characters or whitespaces at the beginning of the string

.NET Framework 4.5+ exclusive functions

| Function/Sub | Description |
|:-------------|:------------|
| Evaluate     | Evaluates a string