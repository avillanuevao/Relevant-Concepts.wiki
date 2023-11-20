# Single Responsibility Principle

A class should have only one reason to change, meaning it should perform a single responsibility.

# Open-Closed Principle

Modification implies changing the code of an existing class, and extension means adding new functionality.

But how do we add new functionality without touching the class? you might ask. This is typically done with the help of interfaces and abstract classes.

# Liskov Substitution Principle

Subclasses should be substitutable for their base classes.

When we use inheritance, we assume that the subclass inherits everything the superclass has. The subclass extends behavior but never reduces it.

Therefore, when a class does not adhere to this principle, it leads to some unpleasant errors that are hard to detect.

# Interface Segregation Principle

This principle states that many client-specific interfaces are better than a general-purpose interface. Clients should not be forced to implement a function they do not need.

# Dependency Inversion Principle

It states that our classes should depend on interfaces or abstract classes rather than concrete classes and functions.

These principles collectively form SOLID, a set of principles that promote maintainability, flexibility, and readability in software design. Following these principles helps create robust and scalable software systems.
