This pattern is code implementation from Chapter 11 "Head First Design Patterns" book.

#####Overview Problem on Book
- The owner of Gumball machine want to monitor the Gumball Machine and create a report that can be printed out and sent back to the CEO
- So, we need location each Gumball Machine to get information about inventory and machine state and doing monitoring over the network

#####Module Pattern
To solve the problem above, we can use a design pattern. It is Proxy Pattern.
- Remote proxy acts as a local representative to a remote object
- Remote object is an object that lives in the heap of a different Java Virtual Machine (JVM)
- Local representative is an object that we can call local methods on and have them forwarded on to the remote object

**Proxy Pattern**:
provide a surrogate or placeholder for another object to control access to it
  - a **remote proxy** controls access to a remote object over the network and the proxy acts as local representative for an object that lives in a **different JVM**
  - a **virtual proxy** controls access to a resource that is expensive to create. Virtual proxy no need request over the network because it creates the real subject in the **same JVM** with the client, so the proxy delegates requests directly to the real subject. The example of this proxy is managing the background loading and showing the image if the image is fully retrieved from the network for displaying CD cover case. 
  - a **protection proxy** controls access to a resource based on access right
  - There are components of Proxy Pattern:
      1. Client = Client object and Stub
      2. Server = Service object and Skeleton
  - different things Proxy and Decorator pattern are: Proxy -> controlling access to object that live in the same machine or another machine and protecting from unwanted access also keep their GUI from hanging up from big object to load, decorator -> just decorate and add the behavior