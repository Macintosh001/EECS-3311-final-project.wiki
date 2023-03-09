Welcome to the Inventory Management System wiki!

This wiki contains information regarding our evolving design philosophy, planning documents and class/architectural diagrams.
Please read on to get insight into our teams development process.

**Refer back to this document as changes are made periodically to meet the demands of the clients!**

***

## Iteration 1 Architecture Sketch

[Iteration 1 sketch](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/Iteration_1_Architecture.pdf)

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

[Iteration 1 class diagram](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/Iteration_1_UML.pdf)

***

## Design Decisions

### Display

The `Display` class as it stands currently, at the end of iteration 1 is a standalone class. We made this choice in order to ensure that the  MVP would be delivered to client on schedule. We are currently devoting resources in order to research design patterns that may help us in implementing a more robust presentation layer capable of handling changes like extra features ect. An update to the design in this layer is in the works and will be the focus of the next iteration. Some patterns of consideration are MVC (Model View Controller) or MVVM (Model-View_ViewModel). Also the `Display` class knows no information about the `Objects`, `Logic` or `Persistence`. It interacts with `Logic` through the interface `ILogic`, thereby shielding it from any changes to the `Logic`. We are also considering segregating the interfaces to better adhere to ISP and SRP.

### Logic

The business logic is split into an interface `ILogic` and an implementation `Logic`. Later we might split up the functionality, but for now it's not needed. The `ILogic` interface can be used by the `Display` package as a go-between to interact with the database. If there is an action that the user can take, there should be a corresponding function in the `ILogic` interface.

The `Logic` class implements these functions. The `Logic` class is also responsible for assigning barcodes to new products that are added to the database. That is why it stores the value of the `nextBarcode` as one of it's private fields.

### Database

Database design justification: The database interaction code is stored in the persistence package and currently (at the end of iteration 1) consists of a `Database` interface and a `DatabaseStub` class that implements this interface. A Persistence class will be added in later iterations that will also implement the `Database` interface. This design ensures that the DatabaseStub and Persistence classes will have the same functionality (except that changes in `Persistence` will survive when the app is closed), so that in the appropriate context, the appropriate implementation can be used without changing the functionality of the larger app. That is, `DatabaseStub` is meant to be used during testing, as it is initialized with fixed data so that upon instantiation, it will have predictable and reliable behavior perfect for the testing context. The `Persistence` class, on the other hand, will be used when users are performing real changes to their inventory. So, the interface allows a seamless switch between these contexts without modification to the other layers of the app. Besides the interchangeability of classes, the interface design hides from the logic layer which type of storage (stub or persistence) that it is actually using, so that the app can function independently of the absence of a proper database at this stage. Finally, this design ensures that all database functionality is separate from all other layers, meaning the logic layer need only request an appropriate service from the database interface it interacts with, and the implementation classes can handle this request without the logic seeing any database functionality.

## Other Documents

[Iteration 0 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/Iter0%20-%20Initial%20Planning.pdf)

[Iteration 1 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/Iter1%20-%20Planning_Doc.pdf)

[Initial Design](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/MVP%20UML.pdf)