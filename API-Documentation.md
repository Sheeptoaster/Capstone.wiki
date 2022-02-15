## API Routes

### Users
***
GET '/api/users/:userId'
Will return user information.

PUT '/api/users/:userId'
Allows user to update their information.

PUT '/api/users/:userId/balance'
Run on transactions to update the user balance.

GET '/api/users/:userId/transactions'
Will allow user to see previous transactions


### Portfolios
***
GET '/api/portfolios/:userId'
Allows user to view their portfolio.

POST '/api/portfolios/:userId'
Run when user purchase a stock

PUT '/api/portfolios/:userId'
Run when user purchases or sells partial amount of stock already owned.

DELETE '/api/portfolios/:userId'
Run when user sells all of a particular stock in portfolio.



### Watchlist
***
GET '/api/watchlists/:userId'
Allows user to view their watchlist.

POST '/api/watchlists/:userId'
Allows user to add stock to their watchlist.

PUT '/api/watchlists/:userId'
Will allow user to update price alert value on stock currently in watchlist.

DELETE '/api/watchlists/:userId'
Removes a stock from user's watchlist.



## Stocks
***
GET '/api/stocks/'
Returns overview of all stocks.

GET '/api/stocks/:stockId'
Allows user to view more details on individual stock.

POST '/api/stocks/'
Allows user to add a stock.

PUT '/api/stocks/:stockId'
Allows a user to update stock name/ticker.

DELETE '/api/stocks/:stockId'
If stock value drops to 0 stock is deleted from DB.

GET '/api/stocks/:stockId/history'
Returns historical price data on an individual stock.

POST '/api/stocks/:stockId/history'
Adds current timestamp and price to historical price data for a stock.

DELETE '/api/stocks/:stockId/history'
When historical data table for stock is over threshold, will remove older historical data.

