This pattern is code implementation from Chapter 3 "Head First Design Patterns" book.

#####Overview Problem on Book
- There are Starbuzz Coffee that growing fast coffee shop around city. Because they've grown so quickly, they're scrambling to update their ordering system to match their beverage offerings.
- If the customer order coffee, they can also ask for several condiments like steamed milk, soy, and mocha (otherwise known as chocolate), and have it all topped off with whipped milk.
- The system use Beverage class as abstract class and subclassed by all beverages varian, then it has a method abstract as well to calculate all beverage, it is cost().
- Because they have so many varians of condiments and beverages, it can make a class explossion on the system.
- They make get and set the boolean values for the condiments as well. but it can make some potential problems if the design might need to change in the future.

#####Module Pattern
To solve the problem above, we can use a design pattern principles and a pattern. They are:
  1. Classes should be open for extention, but closed for modification.
    * It means that feel free to extend our classes with any new behavior (extensions), but it must remain closed to modification because we spent a lot of time getting this code correct and bug free, so we can;t let you alter the existing code.
    * in this principle, Allowing classes to be easily extended to incorporate new behavior without modifying existing code.

**Decorator Pattern**:
attached additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.
- decorators have the same supertype as the objects they decorate.
- we can use more than one decorators to wrap object.
- the decorator adds its own behavior either before and/or after delegating to the object it decorates to do the rest of the job.
- objects can be decorated at any time dynamically at runtime.

#####Content of Project
This project implemented decorator pattern and strategy pattern (chapter 1) because there are calculate cost of beverage and condiments, also there are several kind of size coffee glasses. They are Tall (big), Grande (Medium), and Venti (small).