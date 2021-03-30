Detailed Link:
https://docs.google.com/document/d/1YDYooGj6iCC5xw5CiWuOHhJdbNElfI3q9iTLjIUF-6k/edit

Web Development – Final Project [P2 - Prototype]
StockMeister
 
Project Prototype

StockMeister is built on multiple components and is used in various pages. It makes use of finance APIs such as Twelvedata, Yahoo Finance, CoinGecko and NewsAPI to provide relevant, real-time financial data to its users to help them make better decisions on where to invest their money.

As of now StockMeister is a functional prototype, we have integrated most of these APIs in our Home page and Search page - that contains multiple sections as explained in the next section.

Search Page

Crypto Section
Search Crypto – The cryptocurrency search makes use of the coingecko API. Navigating to the Search page changes the route to “/search”. By default you are taken to the cryptocurrency search section i.e., “/search/crypto”. On load, all crypto currencies are loaded on the page in a list view. The list contains details of each coin such as the current price, volume, percentage change in 24hrs, market cap and the coin’s image logo. The search is fast and works on change of input to the search field. One can search using the coin’s name, symbol or it’s identification name.
Examples: searching for “bitcoin”, “BTC” for bitcoin and related coins, or “XRP”, “ripple” for Ripple coin


Details/ Results – Clicking on the list view on the search results, will route to “/search/crypto/<coinId>/details”. The details page makes an API call to a few other endpoints of coingecko. This returns the historical data for the coin - day(24hrs), week and year. Also, get specific details of each coin such as, total supply, volume, ATH, 24Hr high and 24Hr low. It also visualizes the historical data as a line graph using chartjs. All API calls are made using Axios.
Examples:


Stocks Section
Search Stocks – The stocks search section makes use of the TwelveData API’s search endpoint “/symbol_search”. Searching for stocks section navigates you to “/search/stocks”. The matching stocks are populated in a similar listview fashion. Each row is a component and has info such as exchange, currency, name of the stock and symbol. One can search for the name or symbol and relevant matches will populate on change.
Examples: searching for “american”

Details/ Results (In Progress) – Clicking on one of the search results will route to “/search/stocks/<stockId>/details''. The details page similarly will have graphs with historical data and insights on the selected stock. This section makes use of the TwelveData API.

People Section (In Progress)
Search People – As of now, the search UI is complete. But the functionality isn’t. This is a work in progress and will be complete for Demo 1. Clicking on the people section will route to “/search/people”. This section will display users (Traders and Portfolio Managers) as list/cards. If the user is logged in, they can follow the user and see basic details. For anonymous users, the “follow” option is disabled. This feature makes an API call to our NodeJs backend.
Details/ Results – On clicking on the search results, you are routed to “/search/people/<profileId>/details''. This will provide more insights on the selected user (Trader or Portfolio manager). Certain details such as followers, following, contact info and other info will be visible based on if the user is logged in or is anonymous.

Home Page

Trending Stocks
General Strategy – Our approach to fully develop this application is to tackle one component at a time. Once a component is completely built, we move to the next component and so on. We test if components work with one another and finally test the end to end flow of each workflow. We have divided the responsibilities amongst us based on our expertise and experience to expedite the development and also follow the best practises at each phase.

Top 100 Cryptocurrencies
Technical Overview – StockMeister is a full-stack MERN app. The frontend is built on multiple functional react components that are reusable. We are using hooks and redux to main state in the application.

News Page (In Progress)

This page makes use of NewsAPI. This is currently in progress and will be available soon. This will get financial news and the results will be filtered or selected based on if the user is logged in or is anonymous.

Project Links & Resources

React Client : stockmeister.herokuapp.com
React Client Git: https://github.com/mansukhp96/Stockmeister
Node Backend : <yet to be published>
Node Backend Git : https://github.com/mansukhp96/stockmeister-server 
Database : Mongodb Cloud Atlas
