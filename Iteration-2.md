Welcome to The Inventory Manager's wiki!

This wiki contains information regarding our evolving design philosophy, planning documents and class/architectural diagrams.
Please read on to get insight into our teams development process.

**Refer back to this document as changes are made periodically to meet the demands of the clients!**

***

## What is The Inventory Manager?

The Inventory Manager (TIM) is an inventory management system design for a grocery store. It has the following main features.

- See and manage the products currently in stock
- Order new stock
- A Point-of-Sale system to buy things


***

## Architecture Sketch

![iter2-arch](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Architecture.png)

***
## The Design of Each Package

### Application

![iter2-app](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Application.png)

The Application package simply houses the entry point for the application. It also has a class `DBConnectionWindow` to allow the user to enter the username and password for their local SQL database which is needed for operation.

### Display

![iter2-ui](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20UI.png)

...display class stuff...

### Logic

![iter2-logic](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Logic.png)

This application has five main functions, each with their own separate logic class. This separation of concerns promotes low coupling and high cohesion within the logic classes. Each logic class has a corresponding "view" in the user interface. Also, since `StockManagingLogic` and `StockCheckingLogic` share a lot of behavior, the shared behavior is inherited from `StockCheckingLogic`. This obeys the Liskov Substitution Principle.

Also, since the logic classes are responsible for validating the input from users, (For example, putting a word in a textbox that only accepts numbers), we have added `Validator` classes which do the validation, so that the same code isn't duplicated in each logic class. The same is done with the `TableEntryGenrator`. The purpose of the `TableEntryGenrator` is to act as an **adapter** between lists of domain objects, and arrays of strings used by a `JTable`.

***

Iteration 2 UML Diagram

[Iter2-UML](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iter2-UML.pdf)

***

## Design Decisions


## Other Documents

[Iteration 0 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iter0%20-%20Initial%20Planning.pdf)

[Iteration 1 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iter1%20-%20Planning_Doc.pdf)

[Iteration 2 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/Iter2%20-%20Planning%20Document.pdf)

[Initial Design](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/MVP%20UML.pdf)
