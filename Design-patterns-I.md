# Adapter

- **Objective:** Adapt the interface of an existing class to make it compatible with another expected interface.
- **Key elements:** Existing class, Target class, Adapter.
- **General steps:**
  1. Define the target interface that is expected.
  2. Implement the adapter class that wraps the existing class and provides the target interface.
  3. In the adapter, map the methods of the target interface to the corresponding methods of the existing class.

# Bridge

- **Objective:** Separate abstraction from its implementation, allowing both to evolve independently.
- **Key elements:** Abstraction, Implementation, Concrete abstraction class, Concrete implementation class.
- **General steps:**
  1. Define the abstraction and its interface.
  2. Define the implementation and its interface.
  3. Implement concrete classes for abstraction and implementation.
  4. In the concrete abstraction class, use an object of the concrete implementation class to perform operations.

# Composite

- **Objective:** Treat individual and composite objects uniformly, as if they were part of a hierarchy.
- **Key elements:** Component, Leaf, Composite.
- **General steps:**
  1. Define a common interface for all components.
  2. Implement the leaf class that represents individual objects.
  3. Implement the composite class that contains a collection of components and provides methods to manipulate them.

# Decorator

- **Objective:** Add additional functionality to an object dynamically without modifying its structure.
- **Key elements:** Component, Decorator, Concrete decorator.
- **General steps:**
  1. Define a common interface for the component and the decorator.
  2. Implement the component class that represents the base object.
  3. Implement the abstract decorator class that implements the interface of the component and contains a reference to the component.
  4. Implement concrete decorator classes that extend the abstract decorator and add additional functionality.

# Facade

- **Objective:** Provide a unified and simplified interface for a set of complex subsystems.
- **Key elements:** Facade, Subsystems.
- **General steps:**
  1. Identify existing subsystems and their interfaces.
  2. Implement the facade class that provides methods to interact with subsystems in a simplified manner.
  3. In the facade, use subsystem methods as needed to perform more complex operations.

# Flyweight

- **Objective:** Optimize object usage by sharing common data, reducing redundancy, and memory consumption.
- **Key elements:** Flyweight object, Flyweight factory, Context.
- **General steps:**
  1. Identify intrinsic and extrinsic data of objects.
  2. Implement the flyweight class representing shared objects and storing intrinsic data.
  3. Implement the flyweight factory creating and managing flyweight objects.
  4. In the client, use the context to provide extrinsic data and obtain instances of flyweight objects from the factory.

# Private Class Data

- **Objective:** Encapsulate the data of a class in a separate class to hide the internal representation and protect the data.
- **Key elements:** Original class, Private data class.
- **General steps:**
  1. Define the original class containing methods and business logic.
  2. Define the private data class storing the data of the original class and providing methods to access them.
  3. In the original class, use the private data class to store and manipulate internal data.
