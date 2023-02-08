Welcome to the Inventory Management System wiki!

This wiki contains information regarding our evolving design philosophy, planning documents and class/architectural diagrams.
Please read on to get insight into our teams development process.

**Refer back to this document as changes are made periodically to meet the demands of the clients!**

***

## Iteration 1 Architecture Sketch

[Iteration 1 sketch](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iteration_1_Architecture.pdf)

***

Here is a list of the packages and source code files that constitute the application thus far

**application**
  - App.java

**logic**
  - ILogic.java
  - Logic.java

**display**
  - DisplayTable.java

**persistence**
  - Database.java
  - DatabaseStub.java

**objects**
  - Filter.java
  - Product.java
  - ProductList.java

***

##  Iteration 1 Class diagram

[Iteration 1 class diagram](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iteration_1_UML.pdf)

***

## Design Decisions

### Display

The Display class as it stands currently, at the end of iteration 1 is a standalone class. We made this choice in order to ensure that the  MVP would be delivered to client on schedule. We are currently devoting resources in order to research design patterns that may help us in implementing a more robust presentation layer capable of handling changes like extra features ect. An update to the design in this layer is in the works and will be the focus of the next iteration. Some patterns of consideration are MVC (Model View Controller) or MVVM (Model-View_ViewModel). Also the Display class knows no information about the Objects, Logic or Persistence. It interacts with Logic through the interface ILogic, thereby shielding it from any changes to the Logic. We are also considering segregating the interfaces to better adhere to ISP and SRP.

## Other Documents

[Iteration 0 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iter0%20-%20Initial%20Planning.pdf)

[Initial Design](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/MVP%20UML.pdf)