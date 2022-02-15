## Components

### Landing Page
***
Login Form

Signup Form

Demo User Button


### Homepage
***
All Stocks

Top Movers

Biggest Price Drop


### Sidebar
***
User HUD (Small Overview of User Information)

Home Button

Portfolio Button

Watchlist Button


### User Dashboard
***
More detailed User Information

Overview of Portfolio

Overview of Watchlist


### Portfolio
***
Detailed Table of Owned Stocks


### Watchlist
***
Detailed Table of Stocks on User's watchlist


### Stocks
***
View showing details of stock information/price chart



## Frontend Routes

### Splash Page `/` Displays Login/Signup Forms if not authenticated
### Splash Page `/` Displays Homepage if user authenticated

### User Dashboard `/p/:id`

### User Portfolio `/p/:username/portfolio`

### User Watchlist `/p/:username/watchlist`

### Detailed View of Stock Information `/stocks/:stockId`

