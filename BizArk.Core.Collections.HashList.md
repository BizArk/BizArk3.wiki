[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Represents a generic collection of key/value pairs. The enumerator returns the values in the order added to the list.

## Properties
* `public TValue this[TKey key] { get; set; }` - Gets or sets the value for the given key. When setting new value, the item is appended to the list. Throws KeyNotFoundException if the key is not found.
* `public TValue this[int index] { get; set; }` - Gets or sets the value at the designated index.
* `public int Count { get; }` - Gets the number of items in the list.
* `public bool IsReadOnly { get; }` Gets a value that determines if the list if readonly.
* `public ICollection<TKey> Keys { get; }` Gets the collection of keys.

## Methods
* `public void Insert(int index, TKey key, TValue value)` -  Adds the value to the list.
* `public void Add(TKey key, TValue value)` -  Adds the value to the list.
* `public bool Remove(TKey key)` -  Removes the item from the list.
* `public bool Remove(TValue value)` -  Removes the item from the list.
* `public void RemoveAt(int index)` -  Removes the value at the designated index.
* `public void Clear()` -  Removes all the items from the list.
* `protected TValue GetValue(TKey key)` -  Gets the value from the list.
* `public TValue GetValue(TKey key, TValue dflt)` -  Gets the value from the list. If the key is not in the list, returns the default value.
* `public bool TryGetValue(TKey key, out TValue value)` -  Gets the value from the list. Returns true if the value exists, otherwise false.
* `protected int SetValue(TKey key, TValue value)` -  Sets the value in the list.
* `public bool ContainsKey(TKey key)` -  Determines if the key is in the list.
* `public bool Contains(TValue item)` -  Determines if the item is in the list.
* `public int IndexOf(TKey key)` -  Gets the index of the given item.
* `public int IndexOf(TValue value)` -  Gets the index of the given item.
* `public TKey GetKey(TValue value)` -  Gets the key based on the value.
* `public TKey GetKeyFromIndex(int index)` -  Gets the key based on the index.
* `public IEnumerator<TValue> GetEnumerator()` -  Gets the enumerator for the list.
* `public TValue[] ToArray()` -  Gets an array of the values
