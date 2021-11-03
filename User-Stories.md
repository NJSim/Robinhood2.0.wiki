# User Stories

## User

### Sign up
* As an unregistered user I want be able to create an account in order to interact with the website.
    * When I'm on the **signup page**
        * I want to enter my email address and password in order to create an account.
            * When I signed up successfully
                * I want the website to log me in
            * When I sign up unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want to website to retain OK data so I do not have to re-enter it (except password)

### Log In
* As an unauthenticated user I want to be able to log into my account so I can have access to the website and see my portfolio.
    * When I'm on the login page
        * I want to enter my email address and password in order to log in.
            * When I log in successfully
                * I want the website to redirect me to the **home page**.
                * I want the website's sign up and log in page to be unavailable.
            * When I log in unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want the website to display a cleared log in form.
### Demo User
* As an unauthenticated and unregistered user I want to be able to visit the site as a guest with full functionality
    * When I click the 'Demo User' login button
        * I want the website to redirect me to the **home page**.
    * As a demo user, when I click the log out button
        * I want the website to redirect me to the **splash page**.
        * I want the website to remove my log in session. 
### Log Out
* As an authenticated user I want to be able to log out of my account so I can protect my account's privacy.
    * When I click the log out button
        * If I log out successfully
            * I want the website to redirect me to the **splash page**.
            * I want the website to remove my log in session.
        * If I log out unsuccessfully
            * I want the website to display the log out errors so I can try again.
## Portfolio
* As an authenticated user, I want to be able to view my personal portfolio on the dashboard in order to monitor my assets. 
     * My portfolio will contain a graph which will give me past week or month history of my portfolio health in order to know where my overall profits/losses stand.
          * In the top left corner of the graph, the current dollar amount will be shown which can change as my mouse scrolls over different points in time on the graph.
          * In the bottom left corner of the graph, I will be able to toggle between past week and past month data in order to change my portfolio perspective.
     * Below my portfolio will be a clickable div which will drop down and display each individual security I own. Each row will display my purchase price, the current price, and my current P/L (profit/loss).

## Stocks (Individual View)
* From the search bar or from my watch list, I will be able to click on a stock symbol and go to its individual page in order to view the stock details.
* On an individual stock page, I will be able to view a graph which will give me past week or month history in order to view how a company's stock is performing.
     * In the top left corner of the graph, the current dollar amount will be shown which can change as my mouse scrolls over different points in time on the graph.
     * In the bottom left corner of the graph, I will be able to toggle between past week and past month data in order to change the stock performance perspective.
* Below the stock's graph will be a div containing company details (stock volume, # of employees, headquarters location, and CEO).
* To the right of the stock graph will be a transaction div where I can create market orders (immediate) or limit orders (pending based on limit price).

## Stocks (Buy, Sell, Limit Order)
### Buying Stocks
* As an authenticated user I want to be able to **purchase** shares of a stock from the individual stock page.
     * On the right side of the stock page, I want to be able to select how many shares I will be purchasing in the transaction div and click a submit button to execute the order.
          * If any errors occur, I want to the page to display the errors within the transaction div so I can correct them and complete my transaction.

### Selling Stocks
* As an authenticated user I want to be able to **sell** shares of a stock from the individual stock page.
     * On the right side of the stock page, I want to be able to select how many shares I will be selling in the transaction div and click a submit button to execute the order.
          * If any errors occur, I want to the page to display the errors within the transaction div so I can correct them and complete my transaction.

### Limit Orders
_A limit order is a type of order to purchase or sell securities at a specified price or better._

> _With a buy limit order, the security will only be purchased at the user desired limit, **or lower**._

> _With a sell limit order, the security will only be sold at the user desired limit, **or higher**._

* As an authenticated user I want to be able to create limit orders on stocks from the individual stock page. A limit order dropdown will be available on the transaction div to the right of the stock graph in order to create the pending order. 
* Within the limit order dropdown I will be able to select my order type (Buy/Sell) and the specified limit amount. Once placed, the order should populate on my **_Orders_** page for me to view. 
     * I will to be able to edit or delete my limit orders from **_Orders_** page in order to change my desired order type or limit. 

## Stock Watch Lists
* From the dashboard (authenticated home page), on the right hand side of my portfolio graph, I will be able to view my custom stock watch lists, which contain stocks that I inserted into the lists, in order to monitor stocks I am interested in or have stake in.
* I will be able to create a new watch list by clicking on the **'+'** icon in the top right corner of the watchlist div.
* I will be able to edit or delete a watch list by clicking on the **'...'** icon that appears when I hover over it.
* I will be able toggle the view of the contents in my watch list my clicking on the watch list title within the watch list div.

## Search
* As an authenticated user, the permanent header on the webpage will contain a search box where I can enter company names or ticker symbols in order to search and find a stock. 
* I will be able to click on a search result to redirect me to the individual stock page.