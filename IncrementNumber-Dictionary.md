## IncrementNumber (Dictionary)

This function increments a value of any of Integer, Long, Short, Single, or Double by one. If the key is not found, one will be created with the default value of zero.
```vb
IncrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Integer), EntryKey As TKey)
IncrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Long), EntryKey As TKey)
IncrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Short), EntryKey As TKey)
IncrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Single), EntryKey As TKey)
IncrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Double), EntryKey As TKey)
IncrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Byte), EntryKey As TKey)
```