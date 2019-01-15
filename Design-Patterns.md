Design patterns popularized by 

**Creational:**

**Structural:**

**Behavioral:**
* Strategy Design Pattern: (also known as the policy pattern) is a behavioral software design pattern that enables selecting an algorithm at runtime. Instead of implementing a single algorithm directly, code receives run-time instructions as to which in a family of algorithms to use.
  1.   Encapsulate what varies
  2.   Favor composition over inheritance
  3.   Program to interfaces, not implementation

* Momento Design Pattern: (though of as the "undo" pattern) When implementing this there is an Originator that has State. The State of the Originator is what is presented on your screen. The mementos are saved states to be reused later if needed, and are managed by a Caretaker. The Caretaker can't read the momentos, but manages them.

* Facade Pattern -Creates a simple interface for a complex system. It provides entry points for each level of software. It solves poorly designed systems. This is a pattern that is often used/applied to an existing codebase