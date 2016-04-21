This pattern is code implementation from Chapter 6 "Head First Design Patterns" book.

#####Overview Problem on Book
- Getting project about to make a home automation using remote control that has capability to on/off button in every slot (7 slots), global undo button to reverse command.
- Home automation actually has set of Java classes from previously vendor to control home automation device.
- But, they have several options design that can solve this problem, after a long disscussion, finally they get the best solution.

#####Module Pattern
To solve the problem above, we can use a design pattern principles and a pattern. They are:
  1. Learning from Objectville Dinner case
        * Order slip (as **order**): encapsulate request to prepare meal
        * Waiters (as **invoker**): take order slip and invoke orderUp() method (as **execute()**)
        * Short order cook (as **receiver**): implement all methods that are needed to create meal and get instruction from order slip
        * Customer (as **client**)
        * takeOrder() method (as **set command()**)
  2. Trying implement Command Pattern to Remote Control: client -> create -> execute command -> set command to -> invoker -> execute -> command -> give action to -> receiver.
        * Remote control as invoker
        * lightOffCommand as command object
        * light as vendor class
        * RemoteLoader as client
        * Command as order
  4. **NoCommand** class is object that doesn't have meaningful, object to return -> null object
  3. There is also **Macro Command** that can give several command in the same time.

**Command Pattern**:
encapsulates a request as an object, thereby letting you parameterize other objects with different requests, queue or log requests, and support undoable operations. There are several componenets:
- **Client**: responsible for creating a ConcreteCommand and setting its receiver
- **Invoker**: include setCommand() inside this class, holds a command and some point ask the command to carry out a request by calling its execute() method
- **Command**: declares as a interface for all commands, include execute() and undo()
- **Receiver**: knows how to perform the work needed to carry out the request
- **Concrete Command**: include execute() ad undo() method