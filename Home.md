Welcome to the CPPLists wiki!

Below you'll find a list of the functions available for the List class.

	// Adds a new value to the end of the list.
	void Add(T value)
	
	// Adds all the elements of an array to the end of the list.
	void AddFrom(T[] array, int size)

	// Removes all the list's elements.
	void Clear()

	// Returns whether or not the list contains a certain value.
	bool Contains(T value)

	// Returns whether or not the list contains all the values in a certain array.
	bool ContainsAll(T[] array, int size)

	// Copies all elements in the list to an array.
	void CopyTo(T[] array)

	// Overloaded. Copies all elements in the list to an array from the specified index.
	void CopyTo(T[] array, int from)

	// Overloaded. Copies all elements in the list to an array in the specified range.
	void CopyTo(T[] array, int from, int to)

	// Returns the value at the specified index in the list.
	T Get(int index)

	// Returns the first value of the list.
	T GetFirst()

	// Returns the last value of the list.
	T GetLast()

	// Inserts a value at the specified index, pushing all other values back.
	void Insert(T value, int index)

	// Inserts all the values of an array at the specified index, pushing all other values back.
	void InsertArray(T[] array, int index)

	// Prints the contents of the list via the standard output (cout)
	void PrintList()

	// Removes a value from the specified index.
	void Remove(int index)

	// Sets the value of the specified index.
	void Set(int index, T value)

	// Returns the size of the list.
	int Size()

	// Copies the list to a new array and returns it.
	T* ToArray()