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
<img src="https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Architecture.png" width="800" height="500" />

***
## The Design of Each Package

### Application

![iter2-app](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Application.png)

The Application package simply houses the entry point for the application. It also has a class `DBConnectionWindow` to allow the user to enter the username and password for their local SQL database which is needed for operation.

### Display

![iter2-ui](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20UI.png)

For the design of UI we made some changes that were necessary after we encountered issues found during testing. There are multiple "views" in the UI and each view is stored in the `Display` class which extends `JFrame`. `Display` holds references to all the `JPanels` that make up the other views, also only the relevant `JPanel` is visible while all others are not. We used a stack to remember the last view in a sequence so a simple back button feature can be implemented. This approach has allowed us to preserve state and allow for easier less complex transitions between views. Our view classes are pretty big due to the process of building components in swing. We are aware of the redundancy and plan to simplify the process of building views using the **Builder Pattern**. This design change has been pushed back to iteration 3 which has given us time to flesh out the core application and refine the functionality.

### Logic

![iter2-logic](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Logic.png)

This application has five main functions, each with their own separate logic class. This separation of concerns promotes low coupling and high cohesion within the logic classes. Each logic class has a corresponding "view" in the user interface. Also, since `StockManagingLogic` and `StockCheckingLogic` share a lot of behavior, the shared behavior is inherited from `StockCheckingLogic`. This obeys the Liskov Substitution Principle.

Also, since the logic classes are responsible for validating the input from users, (For example, putting a word in a textbox that only accepts numbers), we have added `Validator` classes which do the validation, so that the same code isn't duplicated in each logic class. The same is done with the `TableEntryGenrator`. The purpose of the `TableEntryGenrator` is to act as an **adapter** between lists of domain objects, and arrays of strings used by a `JTable`.

### Persistence

![iter2-db](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Database.png)

...db desctiption...

### Objects

![iter2-obj](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Objects.png)

These are the domain objects for our application. They are all basically data classes of one sort. `Product`, `Orderable`, and `Coupon` all represent rows in their respective database tables. They are used to allow the business logic to communicate with the persistence/database. `FilterProduct` is an interesting class. It represents a generic range of values used to filter the product database. The persistence classes can use them to generate SQL queries. 

`ErrorMsg` is just a wrapper around a string. A list of error messages can be passed to the `ErrorDialog` class, which displays the errors to the user. This greatly decreases code duplication and is a very cohesive and simple say to do error handling. Finally, the `Result` class is just a way to allow a function to return an object OR a list of errors depending on the input. It is helpful for input validation and many other functions in the code base.

## Other Documents

[Iteration 0 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter0/Iter0%20-%20Initial%20Planning.pdf)

[Iteration 1 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/Iter1%20-%20Planning_Doc.pdf)

[Iteration 2 Planning Document](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/Iter2%20-%20Planning%20Document.pdf)

[Initial Design](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter1/MVP%20UML.pdf)
