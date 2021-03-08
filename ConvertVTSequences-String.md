## ConvertVTSequences (String)

This function converts the VT sequence placeholders that are written in the `<"VTSeq">` format without double quote marks like `<38;5;5>` to parsable version that can be used in consoles. You can use `Console.Write` or `Console.WriteLine` to make use of the parsed sequence. If you write spaces between the `<` and `>` marks, the placeholder will not be parsed.

`ConvertVTSequences(ByRef Str As String)`