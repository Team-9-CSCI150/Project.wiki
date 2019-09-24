<h1> 2. Overall Description </h2>

<p> This section will be a general description of our software, such as some of the functionalities that we think are necessary, how we plan on designing the backend of our software, and some of the constraints of our software.</p>

<br><br><br>

<h2> 2.1 Product Perspective </h2>

<p> We plan on having our software of two parts. The first part of our project will be the backend of the software that will scrub through the web to try and find the best prices for groceries in the user's area. Our software will have to keep a database of the prices for stores' products in specific areas. The second part of our software will be the mobile application which will have to communicate with the database that we have set up and pull relevant information when the user searches for a product. </p> <br>

<p> The backend part of this project will be created using web crawlers which will go to all the grocery stores with an online catalog. They will not be accessed until the user hits search. This will provide the user with the most accurate result since both prices and availability fluctuate throughout the day. We will be using NodeJS to be able to access the sites at any time. As for a database, we see Google Firebase as a good option. One plus is that we can use it to create a REST API, so we can use it over NodeJS to have both the database and API in one. The App will be created using Android Studio or Xcode. </p>

<br><br><br>

<h2> 2.2 Product Functions </h2>
<p> The mobile application will let the user compare local prices of groceries based on their location.The user will search for an item and the application will display every result it can find related to the item along with the price and the location of the store that is selling the item. </p>

<br><br><br>

<h2> 2.3 User Characteristics </h2>

<p> The users that will be using our application are financially responsible consumers who want to be able to search for prices from multiple grocery stores before going out to their grocery shopping. We want the information of the prices of the products to be from the web, so all of the information would already be accessible to the user, hence avoiding having to go the stores to ask for a price list of some of their items and not having the stores interact with the application. </p> <br>

<p> If possible, they will also have the opportunity to put up an alert to other users. These alerts are if; Prices aren't matching with the app compared to the store, there is no more of than item, or the listing in the app differs from store. </p>

<br><br><br>

<h2> 2.4 Constraints </h2>

<p> Some of the constraints for our software is that we won't be able to access every price of every store near the location of the user. Not all stores will have a price listing available online so we will only be able to display the prices that we are able to find online, there are a couple of grocery stores that have price listings online. In addition, most stores do not have an API available to the public, meaning we have to access it using web scapers. </p><br>

<p>Which also brings up another constraint, and that is that all websites have specific rules regarding crawlers in their robots.txt page. So we must follow their rules to access their page. This includes having a User-Agent which is possible with a headless browser. Some sites also have you enter some form of verification if you are going through pages too fast, so we might have to add delays. Also, a websites HTML content is constantly changing so it can easily break the code since we are searching using HTML. We would have to do constant maintenance to fix the code. And as a result, this will impact the UX directly.</p>

<br><br><br>

<h2> 2.5 Assumptions and Dependencies </h2>

<p> An assumption that has to be made is that the user lives near one of the bigger grocery stores that are consistent with posting their prices online. The software is heavily dependent on the prices of bigger stores online.  As for hardware, most phones today have the capable performance to running most apps. However, that does not mean that everyone has these phones yet so we must design an app that is both lightweight, yet meets our specifications. </p><br>

<p> Just as the performance of mobile devices vary, a phone's GPS component also varies. To be able to access a device's GPS interface, the application would have to be adjusted accordingly. </p>

<br><br><br>

<h2> 2.6 Apportioning of Requirements </h2>

<p> In case of a delay in the software development some of the requirements that can be delayed until the next version is the display of whether or not an item is in stock at a grocery store and the user's ability to switch from list-view to map-view in the application. </p>

