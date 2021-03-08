## Dictionary Extensions

Here is the list of dictionary functions/subs under the namespace of DictionaryExts, module Extensions. Select a function/sub:

| Function/Sub             | Description |
|:-------------------------|:------|
| GetKeyFromValue          | Gets a key from a value in the dictionary
| GetIndexOfKey            | Gets an index from a key in the dictionary
| CountFullEntries         | Gets how many non-empty items are there
| CountEmptyEntries        | Gets how many empty items are there
| GetIndexesOfFullEntries  | Gets indexes of non-empty items
| GetIndexesOfEmptyEntries | Gets indexes of empty items
| AddIfNotFound            | Adds an entry to list if not found
| AddOrModify              | Adds or modifies an entry to dictionary
| IncrementNumber (Integer)| Increments number value in key. The key will be created if not found.
| IncrementNumber (Long)   | Increments number value in key. The key will be created if not found.
| IncrementNumber (Short)  | Increments number value in key. The key will be created if not found.
| IncrementNumber (Single) | Increments number value in key. The key will be created if not found.
| IncrementNumber (Double) | Increments number value in key. The key will be created if not found.
| DecrementNumber (Integer)| Decrements number value in key. The key will be created if not found.
| DecrementNumber (Long)   | Decrements number value in key. The key will be created if not found.
| DecrementNumber (Short)  | Decrements number value in key. The key will be created if not found.
| DecrementNumber (Single) | Decrements number value in key. The key will be created if not found.
| DecrementNumber (Double) | Decrements number value in key. The key will be created if not found.
| ContainsAnyOfInKeys      | Checks to see if the keys in dictionary contains any of the targets.
| ContainsAnyOfInValues    | Checks to see if the values in dictionary contains any of the targets.
| ContainsAllOfInKeys      | Checks to see if the keys in dictionary contains all of the targets.
| ContainsAllOfInValues    | Checks to see if the values in dictionary contains all of the targets.

.NET Framework 4.5+ exclusive functions:

| Function/Sub | Description |
|:-------------|:------|
| TryAdd       | Attempts to add the specified key and value to the dictionary