# Abstract Factory

- **Objective:** Create families of related objects without specifying their concrete classes.
- **Key elements:** Abstract Factory, Concrete Factory, Abstract Product, Concrete Product.
- **General steps:**
  1. Define the Abstract Factory interface declaring methods to create objects of the family.
  2. Implement Concrete Factory classes that implement the methods of the Abstract Factory interface to create objects of the family.
  3. Define the Abstract Product interface declaring common methods for the products of the family.
  4. Implement Concrete Product classes that implement the Abstract Product interface to provide specific implementations of the products of the family.

# Builder

- **Objective:** Separate the construction of a complex object from its representation, allowing different ways of construction.
- **Key elements:** Builder, Concrete Builder, Director, Product.
- **General steps:**
  1. Define the Builder interface declaring methods to build the parts of the object.
  2. Implement Concrete Builder classes that implement construction methods and build the object step by step.
  3. Define the Director class that defines the construction order using the methods of the Builder.
  4. Define the Product class representing the complex object being built.

# Factory Method

- **Objective:** Create objects without specifying the exact concrete class at compile time.
- **Key elements:** Creator, Concrete Creator, Product.
- **General steps:**
  1. Define the Creator interface declaring the factory method to create objects.
  2. Implement Concrete Creator classes that implement the factory method and create instances of concrete objects.
  3. Define the Product interface declaring the common interface for objects created by the Factory Method.
  4. Implement Concrete Product classes representing specific objects created by the Factory Method.

# Object Pool

- **Objective:** Avoid costly acquisition and release of resources by reusing previously created objects.
- **Key elements:** Object Pool.
- **General steps:**
  1. Define the Object Pool containing a set of previously created objects available for use.
  2. Implement methods in the Object Pool to acquire and release objects from the pool.
  3. Use the Object Pool to obtain instances of objects instead of creating new objects, thus improving performance and efficiency.

# Prototype

- **Objective:** Create copies of an existing object without knowing its concrete class.
- **Key elements:** Prototype, Concrete Prototype.
- **General steps:**
  1. Define the Prototype interface declaring the method to clone the object.
  2. Implement Concrete Prototype classes that implement the cloning method to create a new instance of the object.
  3. Use the cloning method to create copies of the existing object without knowing its concrete class.

# Singleton

- **Objective:** Ensure that there is only one instance of a class throughout the program.
- **Key elements:** Singleton.
- **General steps:**
  1. Define the Singleton class with a private constructor to prevent direct instantiation.
  2. Implement a static method in the Singleton class that allows clients to get the only instance of the class.
  3. Control access to the unique instance and ensure that only one instance is created throughout the program.
