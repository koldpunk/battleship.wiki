# XML Documentation Comments (C# Programming Guide)
For more detail: https://msdn.microsoft.com/en-us/library/fsbx0t7x.aspx

In Visual C# you can create documentation for your code by including XML elements in special comment fields (indicated by triple slashes) in the source code directly before the code block to which the comments refer, for example:

`/// <summary>`

`///  This class performs an important function.`

`/// </summary>`

`public class MyClass{}`

When you compile with the /doc option, the compiler will search for all XML tags in the source code and create an XML documentation file. To create the final documentation based on the compiler-generated file, you can create a custom tool or use a tool such as Sandcastle.
To refer to XML elements (for example, your function processes specific XML elements that you want to describe in an XML documentation comment), you can use the standard quoting mechanism (&lt; and &gt;). To refer to generic identifiers in code reference (cref) elements, you can use either the escape characters (for example, cref=”List&lt;T>”) or braces (cref=”List{T}”). As a special case, the compiler parses the braces as angle brackets to make the documentation comment less cumbersome to author when referring to generic identifiers.

The compiler observes the following rules when it generates the ID strings:
* No whitespace is in the string.
* The first part of the ID string identifies the kind of member being identified, by way of a single character followed by a colon. The following member types are used:  

![](https://c8.staticflickr.com/9/8187/29308175711_973eb7c308_h.jpg)

* The second part of the string is the fully qualified name of the item, starting at the root of the namespace. The name of the item, its enclosing type(s), and namespace are separated by periods. If the name of the item itself has periods, they are replaced by the hash-sign ('#'). It is assumed that no item has a hash-sign directly in its name. For example, the fully qualified name of the String constructor would be "System.String.#ctor".
* For properties and methods, if there are arguments to the method, the argument list enclosed in parentheses follows. If there are no arguments, no parentheses are present. The arguments are separated by commas. The encoding of each argument follows directly how it is encoded in a .NET Framework signature:  
![xml commenting table](https://c1.staticflickr.com/9/8267/28763694184_8542e96046_h.jpg)  
* For conversion operators only (op_Implicit and op_Explicit), the return value of the method is encoded as a '~' followed by the return type, as encoded above.
* For generic types, the name of the type will be followed by a back tick and then a number that indicates the number of generic type parameters.