## DecrementNumber (Dictionary)

This function decrements a value of any of Integer, Long, Short, Single, or Double by one. If the key is not found, one will be created with the default value of zero.
```vb
DecrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Integer), EntryKey As TKey)
DecrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Long), EntryKey As TKey)
DecrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Short), EntryKey As TKey)
DecrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Single), EntryKey As TKey)
DecrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Double), EntryKey As TKey)
DecrementNumber(Of TKey)(Dict As Dictionary(Of TKey, Byte), EntryKey As TKey)
```