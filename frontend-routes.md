## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `Main`
    + `Watchlist`
    + `Footer`
  + `Login`
    + `Main`



The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
  + `Watchlist`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `UserForm`
+ `/dashboard`
  + `StockIndex`
    + `StockItem`
+ `/users/:userId`
  + `Dashboard`
  + `Watchlist`
    + `StockItem`
      + `Transactions`
