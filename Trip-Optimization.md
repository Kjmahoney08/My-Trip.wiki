## Design: Trip Optimization

#### User Interface
![optimized diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/5f2f19fba39a562694bfa95494f5fb72fffbb7fd/images/optimized2.PNG)

###### User Interface Changes:
A new button(optimize) is added which when pressed, opens up a dialog box with an optimized map as well as an optimized list of places. The user has an option of confirming to optimize after looking at the optimized map and list of places. If confirmed by pressing Optimize, the main map will update to the optimized version and the dialog box is closed. If the user chooses reject, the trip is not optimized and the original trip is shown.


#### Client Components
![Optimize Client Changes Diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/35ce5456379a1203e97e5766ec698d1558e89e24/images/dwitti-Client-Changes-Tour.jpg)


###### Client Changes:
We will be adding a new tourRequest.js file in order to establish communication with the server. It will have three methods of getRequest, getResponse, and getOptimizedList. This sets up communication with the server as well as allows us to just return the list information to other parts of the client. In the Itinerary.js file, we will be adding a new dropdown menu for optimize. This allows us to separate it from the other Trip information. The main additions to this file are the buttons. It will also have a new method for sending the list of places when optimize is clicked, and to set the trip as the optimized list.


#### Server Classes
![Server diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/main/images/New_tour_Opt_server_50.jpg)

###### Server Changes:
For this epic, we will first be adding a tourRequest.json schemas to our server resources as well ass adding tour onto our features list. Plus, we will be adding a tour request to our processRestfulAPI() method on the micro server. That will then call on our tourRequest() file which we will need to create and implement a buildResponse() method inside. That buildResponse method will call a separate file (nearestNeighbor.java) which will create the data structures necessary to run the algorithms as well as complete the calculations for the new optimized trip which will then be sent back to the client as a response.