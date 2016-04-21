This pattern is code implementation from Chapter 2 "Head First Design Patterns" book.

#####Overview Problem on Book
- There are Weather Monitoring System that have 3 players, they are physical weather station, weather data object, display data on app for user. The system will track current weather conditions : temperature, humadity, and pressure.
- Weather data object will pull data from physical weather station then update and display the elements (current conditions, weather statistics, and simple forcast) to app for user.
- Mission in this chapter is create an app that uses weather data object to update three display for current conditions, weather stats, and forecast.
- Making possibility class WeatherData that have method *measurementsChanged()*. Inside of method, there are **currentCondition**.update, **statistic**.update, and **forcast**.update.
- If we code for implementation update on concrete object as shown bold word above, we have no way to add and remove other display element without changing the program in every concrete class.
- Because we use the same method, it is **update()**. We will make this method on interface, so that every concrete class should implement this method.

#####Module Pattern
Let's learn how Newspaper and Magazine work:
  1. Newspaper publisher begin publishing newspaper.
  2. We are as a subscriber will subscribe to a particular publisher and every time there's a new edition it gets delivered to us.
  3. If we are unsubscribe the newspaper, they stop being delivered.

From flow of newspaper and magazine work above, we can get 2 elements, they are publisher and subscriber. On Observer pattern, publisher is subject and subscriber is observer.
So, **publisher (subject) + subscriber (observer) = Observer Pattern**.

To solve the problem above, we can use a design pattern principles and a pattern. They are:
  1. Strive for loosely coupled designs between objects that interact
    * The only thing that subject knows about an observer is that it implements certain interface (the Observer interface).
    * We can add new observer at anytime
    * We never need to modify the subject to add new types of observers
    * We can reuse subjects or observer independently each other, because they aren't tightly coupled
    * Changes to either the subject or an observer will not affect the other

**Observer Pattern**:
- defines one-to-many relationship between set of objects
- when the state of object changes, all of its dependents are notified and update automatically
- subject in observer pattern prefer to push notification to all observer than pull, because if observer come to subject everytime observer want something, observer might have
multiple method call to get all subject state. that observer want.
- different thing implementation of observer from Java and manually created as shown outside package observerusingjava are:
    1. Observer is a class, not an interface
    2. There are setChanged() method
    3. We don't need the register(), remove(), and notifyObserver() at all because we inherit these methods from the superclass