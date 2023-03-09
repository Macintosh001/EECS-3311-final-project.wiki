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

## Iteration 2 Architecture Sketch

![iter2-arch](https://github.com/Macintosh001/EECS-3311-final-project/blob/main/docs/iter2/3311%20UML%20-%20Architecture.png)

***

Here is a list of the packages and source code files that constitute the application thus far

**application**
  - App.java
  - DBConnectionWindow.java

**logic**
  - BarcodeValidator.java
   - OrderLogic.java
   - StockCheckingLogic.java
     - StockManagingLogic.java
   - SaleLogic.java
   - CouponManagerLogic.java

**display**
  - Display.java
    - LoginView.java
    - ManagerView.java
    - EmpployeeView.java
    - AdminView.java
    - OrderView.java
      - PlaceOrderDialog.java
      - RemoveOrderDialog.java
      - UpdateShelfLifeDialog.java
      - AddOrderDialog.java
      - UpdatePriceDialog.java
    - SaleView.java
      - ApplyCouponDialog.java
      - RemoveStockDialog.java
      - ScanDialog.java
      - ErrorDialog.java
    - CouponManagerView.java
      - AddCouponDialog.java
      - RemoveCouponDialog.java
      - UpdateCouponDialog.java
    - StockManagingView.java
    - StockCheckingView.java
  

**persistence**
  - DatabaseManager.java
   - StubProductDatabase.java
   - ProductPersistence.java
   - StubOrderableDatabase.java
   - OrderablePersistence.java
   - StubCouponDatabase.java
   - CouponPersistence.java

**objects**
  - Result.java
  - ErrorMsg.java
  - Product.java
  - Orderable.java
  - Product.java
  - FilterProduct.java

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
