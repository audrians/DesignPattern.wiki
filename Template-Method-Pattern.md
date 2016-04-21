This pattern is code implementation from Chapter 2 "Head First Design Patterns" book.

#####Overview Problem on Book
- Coffee and tea almost have the similar methods step by step in the making but different in implementation. They are:
    * Coffee:
        1. boilWater()
        2. brewCoffeeGrinds()
        3. pourInCup()
        4. addSugarAndMilk()
    * Tea:
        1. boilWater()
        2. steepTeaBag()
        3. addLemon()
        4. pourInCup()
- Those methods above is wrapping in a method, it is prepare(), so what we can do is abstracting prepare receipt because all of them similar in common.

#####Module Pattern
To solve the problem above, we can use a pattern, it is Template Method Pattern.
1. Hollywood Principle: **Don't call us, we'll call you**. This princicple allow low level components to hook themselves into a system, but the high level components determine then they are needed and how

**Template Method Pattern**:
skeleton of an algorithm in method and allows subclasses to provide the implementation for one or more steps without changing the algorithm structure.
- The methods that need to be supplied by a subclass are declared abstract.
- Each step of the algorithm is represented by a method
- this pattern can reduce duplicated code across class that has similar code
- the algorithm lives in one place and code changes only need to be made there (changes just in one class)
- There are an empty or default implementation method declared in abstract class, it is Hook Method. We can give default value in abstract class or override the method in subclass with Hook.
- Abstract class that has a control ability about algorithm will call on the method implementation on subclasses only when they are needed

#####Content of Project
This project implemented template method pattern and strategy pattern (chapter 1) because there are 2 ways pay Gojek for the driver, also there are several kind of services that provided by Gojek. They are GoFood, GoMart, and GoRide.