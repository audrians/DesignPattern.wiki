This pattern is code implementation from Chapter 9 "Head First Design Patterns" book.

#####Overview Problem on Book
- There are Objectville Dinner menu and Objectville Pancake House menu will be merged in a one menu. But both of them have different collection. One of them using Arraylist and the other using Array of object.
- This problem has been solved with Iterator Pattern. But, another problem is keep coming when the owner adding new menu. It is desert submenu. Desert menu is one of menu in Objectville Diner menu. How to manage collection and iterate them with the new problem?

#####Module Pattern
To solve the problem above, we can use a design pattern. It is Composite Pattern.

**Composite Pattern**:
allows us to compose objects into tree structure to represent part whole hierarchies and lets client treat individual objects and compositions of object uniformly.
- Giving us a way to create a tree structure that can handle a nested group of menus and meny items in the same structure
- Allowing us build structure tree that contain both compositions of objects and individual obajects as node. There are composites and leaf elements. Composites hold a set of children, and those children may be other composites or leaf element.
- There are also the Null Iterator used in this chapter. This iterator will be used when a leaf didn't need to iterate, we can give the return value with null value or return an iterator that always return false when hasNext() is called.