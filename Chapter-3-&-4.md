# Welcome to the CSCI 150 Project Wiki!
## Specific Requirements Specification
<h2> 3.1 User Interface </h2> <br>
<p>The app will be named Aisles (subject to change) and will be for iOS devices. Once opened, the user will be presented with the app's launch page. Once the app is initialized, the screen displayed will be a search bar, prompting the user to search for a grocery item. If it is the first time the app has been opened, the user will be guided through to demonstrate how the app functions. </p> 
<br>
<h2> 3.1.1 User Experience </h2> <br>
<p>A first-time user of the mobile application should see the Demo page when he/she opens the application. If the user is not a first-time user, he/she should be able to see the search page directly when the application is opened and can search for any grocery item he/she wishes to search. Once the user searches for a specific item he/she is looking for the application should direct the user to the page where he/she can see different grocery stores that carry the same item the user is looking for. Then the user can click on different stores to compare prices to see which store has the best price for that particular item. If the user clicks on a particular store the application should direct him/her to page that has the stores address. If the user clicks on the address the application should take him/her to the GPS. The app will be responsive and user friendly.</p> 
<h2> 3.1.2 Hardware interfaces </h2> <br>
<p>This mobile application does not require any hardware, so everything will be software based.</p>
<h2> 3.1.3 Software interfaces </h2> <br>
<p>The mobile application communicates with the GPS application to get the location of the store, if the user wants to know the address and location of a particular store and the application will also communicate with the database in order to get the pricing for the items from different stores.</p>
<h2> 3.2 Functional Requirements </h2>
<h4> 3.2.1 User Class 1 - The User </h4>

<span> <h4> 3.2.1.1 Functional Requirement 1.1</h4>
<strong> ID:FR1 </strong><br>
TITLE: Download Mobile App<br> DESC: The user will be able to download the application on Google's Play store. The application will be free.<br> RAT: For user to download app.<br> DEP: None </span>

<span> <h4> 3.2.1.2 Functional Requirement 1.2</h4>
<strong> ID:FR2 </strong><br>
TITLE: Launch Mobile App<br> DESC: The application will provide a demo page for the user upon first launch and the user will be guided with an example search. <br> RAT: In order to view how the app will work<br> DEP: FR1</span>

<span> <h4> 3.2.1.3 Functional Requirement 1.3</h4>
<strong> ID:FR3 </strong><br>
TITLE: Mobile Application - Input Location <br> The user will be prompted to enter their location. There will be multiple options including by; GPS, Zip, City, or Address. <br> RAT: In order for the user to search for stores near the user<br> DEP: FR1</span>

<span> <h4> 3.2.1.4 Functional Requirement 1.4</h4>
<strong> ID:FR4 </strong><br>
TITLE: Mobile Application - Search <br> The application will allow users to search for any grocery in the app's search bar. In addition, he/she will have multiple search options such as searching by location, brand, type, local or chain store, and quantity.<br> RAT: In order for the user to search for a grocery item and compare prices easily.<br> DEP: FR1</span>

<span> <h4> 3.2.1.5 Functional Requirement 1.5</h4>
<strong> ID:FR5 </strong><br>
TITLE: Mobile Application - Search Results <br> Upon searching, the application will display the relevant results in a list-view format. The user will be able to apply filters again such as by price, distance from user's location, brand and preferred store. Only the most relevant results will be shown and the user can indicate how many they want shown. Possible information that can be shown includes but is not limited to: Price, Quantity, Description, Image, and distance in Miles from the user's current location. <br> RAT: In order for the user to receive their search output<br> DEP: FR4</span>

<span> <h4> 3.2.1.6 Functional Requirement 1.6</h4>
<strong> ID:FR6 </strong><br>
TITLE: Mobile Application - Search Results (Further Information) <br> DESC: The User will also be able to see if the current item is in stock. By default, the item will be in stock unless it says otherwise. If the user wants further information, they will have a direct link to the item on the stores website. <br> RAT: In order to see more detail about the item that the user searched for. <br> DEP: FR4, FR5</span>

<ul> <ul> 3.2.4.1 The item will also display if the current item is in stock. As well as if it has a current deal going on. </ul> </ul>
<ul> 3.2.5 The application will also allow the user to switch from list-view to map-view. This will display the results in a map with a pin to indicate store location. </ul>
<ul> 3.2.6 The user will be allowed to return to the previous screen at all times. </ul> </br>

Wireframe: 
<ul> Launch Page example ![Launch](https://i.imgur.com/8g8EEWh.png) </br>
Search Page example ![Home](https://i.imgur.com/BmLmOXZ.png) </ul>
Lucid Chart (https://www.lucidchart.com/documents/view/fdf886b3-734e-402f-9974-709ecbcb7ed1/vEzpy~vmMitj)
</br>

<h2> 4.1 Prioritizing </h2> <br>
<p>First, we are going to focus on the design part. Then, we are going to start implementing and coding it. We are going to start with the basic/main app functions; Test it and make sure it works properly, then step by step add features to the app.</p>
