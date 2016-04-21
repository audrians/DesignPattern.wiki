This pattern is code implementation from Chapter 7 "Head First Design Patterns" book.

#####Overview Problem on Book
- One of a real implementation of adapter pattern is adapter electricity does in the middle plug of our laptop and the european AC outlet. Its job is to adapt the European outlet so that we can plug
our laptop into it and receive power
- Object Oriented Adapter: If we have to develop a system that has been develop by previously vendor, which is existing software system that we should not reopen the class and changing the implementation at all.
What should we do? Let's make a class that adapts the new vendor interface into the one we are expectating. The adapter acts as the middleman by receiving requests from client and converting
them into requests that make sense on the vendor classes. So, there will be: our existing system - adapter - vendor class.

#####Module Pattern
To solve the problem above, we can use a pattern, it is Adapter Pattern.

**Adapter Pattern**:
coverts the interface of a class into another interface the client expected. Adater lets classes work together that couldn't otherwise because of incompatible interfaces.
- Target (as interface): Smartphone
- Adaptee: Smartwatch
- Adapter: SmartwatchAdapter
- There are 2 kind of adapter: Class Adapter(multiple inheritance and we can't use it on java) and Object Adapter (common used).