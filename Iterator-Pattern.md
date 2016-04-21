This pattern is code implementation from Chapter 9 "Head First Design Patterns" book.

#####Overview Problem on Book
- There are Objectville Dinner menu and Objectville Pancake House menu will be merged in a one menu. But both of them have different collection. One of them using Arraylist and the other using Array of object.
- Problem coming when there are waiters that must be print all menu in different way even though they has same goal, it is print all menu.
- It will make a duplicate code to print all of menu, but the owner don't want to change their implementations because it would mean rewriting a lot of code.
- It would be nice if they could find a way to allow them to implement the same interface for their menu.

#####Module Pattern
To solve the problem above, we can use several design pattern principles. They are:
  1. **Single Responsibility**: a class should have only one reason to change. If we allowed the aggregrates implement their internal collection management and iteration methods, the class of aggregate will have more than one
  responsibility and it means more than one area of change. If the internal collection management changes in some way and it can change if the way we iterate changes. So, this principle will guide us to keep each class to
  a single responsibility.

**Iterator Pattern**:
provide a way to access the elements of an aggregate (kumpulan) object sequentially without exposing its underlying representation (don't care the object in the arraylist or array as long as they used iterator).
- it will remove the responsibility for iteration from the aggregate and keep the aggregate focus on managing collection of object.
- Placing the task of traversal on the iterator object, not on the aggregate, which simplifies the aggregate interface and implementation