This pattern is code implementation from Chapter 5 "Head First Design Patterns" book.

#####Overview Problem on Book
- There are many objects we only need one of: thread pools, caches, dialog boxes, registry setting, etc.
- How to make classes that should only be instantiated once?
- If we use Global variable on a class and we assign an object to global variable, then we have to create that object when application begin. What if this object is resources intensive and our application
never ends up using it or what if the object have to create their own instances of file system wrapper(logging, content loading, game state wrapping)?
-  Especially on game apps, most modules in the game can benefit from being able to log diagnostic information. However, passing an instance of our Log class to every single function clutters the method signature and distracts from the intent of the code.

#####Module Pattern
To solve the problem above, we can use a pattern, it is Singleton Pattern.

**Singleton Pattern**:
ensures a class has only one instance, and provides a global point of access to it.
- declaring private constructor
- has a static method called getInstance()
- preventing any other class from creating a new instance on its own
- providing a global access point to the instance

####Sample code in this repo
What if we have multiple threads on Singleton? For dealing with multithread, we can fix it by making getInstance() a syncronized method. You can see the example code for dealing multithread on Singleton using syncronized in **SyncronizedThread class**.
By adding the **synchronized** keyword to getInstance(), we force every thread to wait its turn before it can enter the method. So, it is no way two thread enter the method at the same time.

- Synchronization has fixed the problem, but actually syncronization is expensive. How to improve multithreading on Singleton? Let's check these few options..

1. **Lazily Singleton**: Do nothing if the performance of getInstance() isn't critical to our application. The example code in this project is **LazilySingleton Class**.
2. **Eagerly Singleton**: If application always creates and uses an instance of the singleton or overhead of creation and runtime aspects of the singleton are not onerous, we have to implement singleton like in **EagerlySingleton Class**.
3. **Double-checked locking Singleton**: if the performance is an issue in our use of the getInstance() method then this method of implementing the singleton can drastically reduce the overhead. The example code in this project is **DoubleCheckLockingSingleton Class**.
The volatile keyword ensure that multiple threads handle the instance variable correctly when it is being initialized to the Singleton instance.