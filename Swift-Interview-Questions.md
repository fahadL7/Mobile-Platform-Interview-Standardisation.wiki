**1. What is optional chaining?**

Optional chaining is a process for querying and calling properties, methods, and subscripts on an optional that might currently be nil. If the optional contains a value, the property, method, or subscript call succeeds; if the optional is nil, the property, method, or subscript call returns nil. Multiple queries can be chained together, and the entire chain fails gracefully if any link in the chain is nil.

**2. Difference between Value type and Reference Type?**

The most basic distinguishing feature of a value type is that copying creates an independent instance with its own unique copy of its data. Copying a reference, on the other hand, implicitly creates a shared instance. After a copy, two variables then refer to a single instance of the data, so modifying data in the second variable also affects the original

**3. So if you want to build a new type, how do you decide which kind (Value or Reference type) to make?**

Use a reference type (e.g. use a class) when:
* Comparing instance identity with === makes sense.
* You want to create shared, mutable state.
* When you’re working with Cocoa, many APIs expect subclasses of NSObject, so you have to use a class

Use a value type when:

* Comparing instance data with == makes sense
* You want copies to have independent state
* The data will be used in code across multiple threads

**4. What will be the output of following code?**

`let stringArray = ["User1", "User2", "User3"]`

`var anotherArray = stringArray`

`anotherArray.append("User4")`

`print(stringArray)`

output: ["User1", "User2", "User3"]

**Test


