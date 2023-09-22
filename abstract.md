The `abstract` keyword in C# is used to define abstract classes and abstract methods. It plays a key role in implementing the concept of abstraction in object-oriented programming. Let's break down its usage with examples.

**1. Abstract Classes:**
An abstract class is a class that cannot be instantiated directly. It serves as a blueprint for other classes that derive from it, and it may contain both abstract and concrete (non-abstract) methods. Here's how you define an abstract class:

```csharp
abstract class Shape
{
    public abstract void Draw(); // Abstract method (no implementation)
    
    public void Move()
    {
        Console.WriteLine("Moving the shape.");
    }
}
```

- In this example, `Shape` is an abstract class with an abstract method `Draw()` and a concrete method `Move()`.
- You cannot create an instance of the `Shape` class directly; it's meant to be subclassed.

**2. Abstract Methods:**
An abstract method is a method declared without an implementation in an abstract class. Subclasses must provide an implementation for abstract methods. Here's an example:

```csharp
abstract class Shape
{
    public abstract void Draw(); // Abstract method (no implementation)
}

class Circle : Shape
{
    public override void Draw()
    {
        Console.WriteLine("Drawing a circle.");
    }
}
```

- In this example, `Shape` defines an abstract method `Draw()`.
- The `Circle` class derives from `Shape` and provides an implementation for the `Draw()` method.

**3. Abstract Properties:**
You can also define abstract properties in an abstract class. Like abstract methods, abstract properties lack an implementation but must be implemented by derived classes. Example:

```csharp
abstract class Animal
{
    public abstract string Name { get; set; } // Abstract property
}

class Dog : Animal
{
    private string name;
    
    public override string Name
    {
        get { return name; }
        set { name = value; }
    }
}
```

- In this example, `Animal` defines an abstract property `Name`.
- The `Dog` class derives from `Animal` and provides an implementation for the `Name` property.

**4. Abstract Class as Base:**
Abstract classes are often used as base classes for other classes that share common characteristics. Example:

```csharp
abstract class Bird
{
    public abstract void Fly();
}

class Sparrow : Bird
{
    public override void Fly()
    {
        Console.WriteLine("Sparrow is flying.");
    }
}

class Penguin : Bird
{
    public override void Fly()
    {
        Console.WriteLine("Penguin cannot fly.");
    }
}
```

- In this example, `Bird` is an abstract class with an abstract method `Fly()`.
- Both `Sparrow` and `Penguin` classes derive from `Bird` and provide their own implementations of `Fly()`.

In summary, the `abstract` keyword is used to define abstract classes, methods, and properties in C#. Abstract classes serve as blueprints for other classes, while abstract methods and properties must be implemented by derived classes. Abstraction helps in creating flexible and extensible class hierarchies.