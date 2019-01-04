## Single Responsibility Principle
### Presented by: Heather C.

**S.O.L.I.D.** Principles
Single Responsibility Principle (SRP)
The S of SOLID. The simplest definition is "A class should have only one reason to change".

every module or class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated

Things to consider and terms to know: Cohesion, Coupling, and Robustness.

**Cohesion:** used to describe how relevant code segments within a class are to each other; meaning, if one class is dependent on another and that class changes, those changes may not be relevant to the dependent code segments or classes. This results in poor cohesion, as the change potentially produces effects across multiple classes of the app. ideally, dependent code segments/classes would be broken up into separate classes to reduce impact. Therefore, the higher the cohesion, the better. Meaning greater functionality & re-usability.

**Coupling:** Similar to cohesion, coupling is used to describe how linked modules of an application are to each other; meaning, high cohesion would relate to loose coupling of modules, because their utility is contained within a given module and not across multiple modules.

**Robustness:** Used to describe how well a computer system or algorithm can handle malfunctions and/or mistakes in the code base.

## Open Close Principle
### Presented by: Tanner S.

This principle is rather simple to understand, but vital to high quality software development. You want to write your code to be open for extension, but closed for modification.