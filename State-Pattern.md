This pattern is code implementation from Chapter 10 "Head First Design Patterns" book.

#####Overview Problem on Book
- There are a gumball machine that has several states and actions. States: No Quarter, Has Quarter, Gumbal Sold, and Out of Gumballs. Actions: insert quarter, eject quarter, turns crank, and dispense gumball.
- Every action will show state of gumball machine. So, when implement all of action in gumball machine, it will implement as well state of ball in every action. This could make several duplicate code and code explosion with if statement.
- Randomly, user can get 1 balls as winner after doing 2 game (example of code).

#####Module Pattern
To solve the problem above, we can use a design pattern. It is State Pattern.

**State Pattern**:
allows an object to alter its behavior when its internal state changes. Because the pattern encapsulates state into separate classes and delegates to the object representating the current state. The object will appear to change its class.
- alternative to putting a lots of conditionals in our context by encapsulating the behaviors within state objects
- The State and Strategy pattern have the same class diagram, but they differ in intent.