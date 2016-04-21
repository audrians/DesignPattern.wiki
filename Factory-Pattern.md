This pattern is code implementation from Chapter 4 "Head First Design Patterns" book.

#####Overview Problem on Book
Duck mallardDuck = new MallardDuck();
- Using **new** centainly instantiating a concrete class and it is implementation. Several concrete class being instantiated, and the decision of which to instatiate is made at runtime.
- When we have code that make use a lots of concrete classes, we are looking for trouble because that code may have to be changed as new concrete classes are added.
- When it comes time for changes or extensions, we will have to reopen this code and examine what needs to be added or deleted. As we learned on Chapter 3, design should be "open for extension but closed for modification".
- Pizza store has several menus about pizza, and they make a code creation of pizza in one method with implementation of several steps how to cook pizza in orderPizza(). When there are changes or extensions on creation class
or we want to delete some menu, we have to reopen code as I said before. So, we better off moving the object creation out of the orderPizza() method.
- There are also have several variation of pizza like New York Pizza Store that have more than one different pizza in Chicago Style Pizza Store and may be they have different style cooking the Pizza.

#####Module Pattern
To solve the problem above, we can use a design pattern principles and a pattern. They are:
  1. Simple Factory (not a pattern, just programming idiom)
        * There are PizzaStore which is class as a client of the factory
        * SimplePizzaFactory is factory class where we create pizza, it should be the only part that refers to concrete Pizza class
        * Pizza is product of factory pizza that have several methods about how to cook pizza, and it is abstract class for its concrete product
  2. Different thing Simple Factory and Factory pattern:
        * Factory Pattern: creating a framework that let's the subclasses decide which implementation will be used
        * Simple Factory: encapsulate object creation, but doesn't give us the flexibility of the Factory Method because there is no way to vary the products we are creating
  3. By placing all creation code in one object or method, it will avoid duplication and provide one place to perform maintenance and client depend only upon interfaces rather than concrete class
  4. Depend upon abstractions. Do not depend upon concrete classes

**Factory Pattern**:
an interface for creating an object, but let's subclasses decide which class to instantiate (on Pizza Store, orderPizza() method as a abstract method, so subclasses will run the code and making the Pizza)
- There are **Abstract Creator Class** -> contains implementations for all of the methods to manipulate product and abstract factory method that the subclasses must implement to produce product (e.g: Pizza Store)
- **The Product Class** -> the concrete products by store (e.g: Pizza).