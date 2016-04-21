This pattern is code implementation from Chapter 4 "Head First Design Patterns" book.

#####Overview Problem on Book
- The Pizza Store franchises are located in different regions and ingredients like sauce is not same in Chicago and New York or with another city. So we have one set of ingredients that need to be shipped to New York
and a different set that needs to shipped to Chicago.
- We are going to build a factory to crate our ingredients and the factory will responsible for creating each ingredient in the ingredient family

#####Module Pattern
To solve the problem above, we can use a design pattern principles and a pattern. They are:
  1. Creating a family of ingredients for Pizzas by introducing a new type of factory called Abstract Factory
  2. Abstract Factory gives us an interface for creating a family if products

**Abstract Factory Pattern**:
provides an interface for creating families of related or dependent objects without specifying their concrete classes.
- allows a client to use an abstract interface to create a set of related products without knowing about the concrete products that are actually produced.
- each method in that interface is responsible for creating a concrete product, and we implement a subsclass of the Abstract Factory to supply those implementation
- different things Abstract Factory Pattern and Factory Pattern: Abstract Factory create objects through object composition, Factory Pattern create objects through inheritance