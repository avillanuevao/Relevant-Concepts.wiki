# Chain of Responsibility

- **Usage:** Used when establishing a chain of handler objects, where each object has the possibility to handle a request or pass it to the next object in the chain.
- **Key elements:** Handler class, Link to the next Handler.
- **General steps:**
  1. Define a common interface for the handlers.
  2. Implement concrete handler classes that inherit from the interface and have a link to the next handler.
  3. In each handler, check if it can handle the request and, if it can't, pass it to the next handler in the chain.

# Command

- **Usage:** Used to encapsulate a request as an object, allowing clients to parameterize with different requests, queue or log requests, and support undoable operations.
- **Key elements:** Command class, Receiver class, Invoker class.
- **General steps:**
  1. Define a common interface for commands.
  2. Implement concrete command classes that inherit from the interface and have a reference to the receiver.
  3. Implement the invoker class that takes and executes commands.

# Interpreter

- **Usage:** Used to define a grammar representation of a language and provide a way to evaluate or interpret expressions in that language.
- **Key elements:** Expressions, Context, Interpreter.
- **General steps:**
  1. Define a hierarchy of classes to represent expressions in the language.
  2. Implement the interpreter that evaluates and performs operations on expressions.
  3. Provide a context that stores the information necessary for interpretation.

# Iterator

- **Usage:** Used to provide a way to access elements of a collection sequentially without exposing its underlying implementation.
- **Key elements:** Iterator class, Aggregate class.
- **General steps:**
  1. Define a common interface for the iterator that allows traversing the elements of a collection.
  2. Implement an aggregate class that has a method to obtain an iterator.
  3. Implement a concrete iterator class that traverses the elements of the collection.

# Mediator

- **Usage:** Used to define a mediator object that encapsulates communication and interaction between different objects, avoiding direct communication between them.
- **Key elements:** Mediator class, Colleague class.
- **General steps:**
  1. Define a common interface for the mediator that defines communication methods between colleagues.
  2. Implement a mediator class that contains references to colleagues and handles communication between them.
  3. Implement colleague classes that know the mediator and communicate through it.

# Memento

- **Usage:** Used to capture and externalize the internal state of an object so that the object can be restored to that state later without violating encapsulation.
- **Key elements:** Origin class, Memento class, Caretaker class.
- **General steps:**
  1. Define a memento class that stores the internal state of the origin object.
  2. Implement an origin class that has methods to save and restore the state using memento objects.
  3. Implement a caretaker class that handles the interaction between the origin object and memento objects.

# Null Object

- **Usage:** Used to provide a "null" object that can be used instead of a real object to avoid null checks and simplify the code.
- **Key elements:** Abstract class, Concrete Implementation.
- **General steps:**
  1. Define an abstract class that defines the common interface for all objects.
  2. Implement a concrete class representing a real object and providing its implementation.
  3. Implement a special concrete class representing the "null" object and providing an empty or default implementation of methods.

# Observer

- **Usage:** Used when establishing a one-to-many relationship between objects, so that when the state of one object changes, all dependent objects are notified and updated automatically.
- **Key elements:** Subject (Observed), Observers.
- **General steps:**
  1. Define a common interface for observers.
  2. Implement a subject observed class that maintains a list of observers and notifies observers when a change in state occurs.
  3. Implement observer classes that implement the observer interface and register as observers of the observed subject.

# State

- **Usage:** Used when the behavior of an object changes according to its internal state, and you want to avoid having multiple if-else conditionals to control behavior.
- **Key elements:** State class, Context class.
- **General steps:**
  1. Define a common interface for states.
  2. Implement concrete classes for each state that implement the common interface.
  3. Implement a context class that maintains a reference to the current state and delegates operations to the corresponding state.

# Strategy

- **Usage:** Used when you want to encapsulate different algorithms or strategies and allow them to be interchangeable at runtime.
- **Key elements:** Strategy class, Context class.
- **General steps:**
  1. Define a common interface for strategies.
  2. Implement concrete classes for each strategy that implement the common interface.
  3. Implement a context class that has a reference to a strategy and uses the strategy to perform an operation.

# Template Method

- **Usage:** Used when you want to define the skeleton of an algorithm in a base class, allowing subclasses to provide specific implementations of certain steps of the algorithm.
- **Key elements:** Abstract class, Template Methods.
- **General steps:**
  1. Define an abstract class that contains the algorithm's skeleton in the form of template methods.
  2. Implement template methods that define the general steps of the algorithm and provide hooks for subclasses to implement specific steps.
  3. Create subclasses that inherit from the abstract class and provide concrete implementations for specific steps of the algorithm.

# Visitor

- **Usage:** Used when you want to separate operations performed on a structure of objects from the object structure itself, allowing to add new operations without modifying the classes of the objects.
- **Key elements:** Visitor class, Element classes.
- **General steps:**
  1. Define a common interface for visitors.
  2. Implement concrete visitor classes that implement the interface and provide implementations for each type of element.
  3. Implement element classes that accept visitors and delegate operations to the corresponding visitor.
