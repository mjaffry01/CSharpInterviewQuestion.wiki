In C#, there are several ways to return values from methods or functions. The choice of return type depends on the specific requirements of your code. Here are the main types of return statements in C#:

1. **Return a Value:**
   - This is the most common way to return a result from a method.
   - You specify the return type in the method signature, and then use the `return` keyword to return a value of that type.
   
   ```csharp
   int Add(int a, int b)
   {
       return a + b; // Returns an integer value.
   }
   ```

2. **Return `void`:**
   - Methods declared with a return type of `void` do not return a value. They are typically used for methods that perform actions without producing a result.
   
   ```csharp
   void PrintMessage(string message)
   {
       Console.WriteLine(message); // No return value.
   }
   ```

3. **Return Multiple Values Using `out` Parameters:**
   - You can return multiple values from a method by using `out` parameters. These parameters are used to return values back to the caller.
   
   ```csharp
   void GetMinMax(int[] numbers, out int minValue, out int maxValue)
   {
       // Calculate minValue and maxValue and assign them to out parameters.
       minValue = numbers.Min();
       maxValue = numbers.Max();
   }
   ```

4. **Return Multiple Values Using Tuple:**
   - In C# 7.0 and later versions, you can return multiple values using a `Tuple`. Tuples allow you to return a collection of values of different types.
   
   ```csharp
   (int, string) GetInfo()
   {
       int id = 1;
       string name = "John";
       return (id, name); // Returns a tuple with an integer and a string.
   }
   ```

5. **Return Object Types (Classes or Structs):**
   - You can return objects of user-defined types, such as classes or structs.
   - This is useful when you want to return a complex data structure that encapsulates multiple values.
   
   ```csharp
   Person GetPerson()
   {
       Person person = new Person { Name = "Alice", Age = 30 };
       return person; // Returns an instance of the Person class.
   }
   ```

6. **Return Arrays or Collections:**
   - Methods can return arrays, lists, or other collection types as their return value.
   
   ```csharp
   int[] GetNumbers()
   {
       return new int[] { 1, 2, 3, 4, 5 }; // Returns an integer array.
   }
   ```

7. **Return `null`:**
   - When returning reference types (classes), you can return `null` to indicate the absence of an object.
   
   ```csharp
   string FindItem(string searchQuery)
   {
       // Return null if the item is not found.
       return null;
   }
   ```

8. **Return Exception (throw):**
   - Instead of returning a result, you can throw exceptions to indicate that an error or exceptional condition has occurred.
   
   ```csharp
   void ValidateInput(int value)
   {
       if (value < 0)
           throw new ArgumentException("Input must be non-negative.");
   }
   ```

These are some common ways to return values from methods in C#. The choice of which return type to use depends on your application's requirements and design.