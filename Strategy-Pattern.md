This pattern is code implementation from Chapter 1 "Head First Design Patterns" book. In this repo has 2 examples of strategy pattern implementation, they are Duck and Character.

#####Overview Problem on Book
- There are SimUDuck game that use a large variety of duck species swimming and making quacking sounds. The initial design is use standart OO technique and created Duck superclass from which all types inherit. But the problem is coming when developer add duck behavior fly and quack, because there are concret class named RubberDuck that can't fly and have sound squack, not quack anymore. Let say we have 50 concrete duck, and if there are another duck that can't fly and quack or having different behavior, they have to override method from its superclass so that the concret duck can have suitable behavior. 
- But, that is the dumbest metodology to solve this problem. Because it will produce many duplicates code in 50 concrete duck and if we want to make a little change, for example in flying behavior, it will change also on flying behavior in 50 duck subclasses. 

#####Module Pattern
To solve the problem above, we can use several design pattern principles. They are:
  1. Take what varies and "encapsulate" it so it won't affect the rest of your code. It means, this principle let some part of system vary independently of all other parts. 
    * We know that fly() and quack() are the parts across from general behavior duck, so we will pull those behaviors on another class
  2. Program to an interface, not an implementation.
    * fly() and quack() behaviors will live in a separate class-a class that implements a particular behavior interface. 
  3. Favor **composition over inheritance** and lets change behavior at runtime.
    * HAS-A can better that IS-A. 
    * Composition is action to put two classes together with HAS-A relationship. 
    * HAS-A relationship is each duck has a fly behavior and quack behavior (impelements through interface).
    * IS-A relationship is each concrete duck is duck itself (extends through inheritance).

**Strategy Pattern**: 
- family in algorithm that encapsulate each one and makes them interchangeable. 
- lets the algoritm vary independently from clients that use it.
  

	
