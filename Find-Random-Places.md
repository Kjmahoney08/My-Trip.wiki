## Design: Find Random Places

#### User Interface
![user interface changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/c2753b550a55be0dfe7f39fe8d5d9a76726cfd19/images/T18-Find-Place-UIv2.jpg)

##### User Interface Changes: 
For this epic we will be adding a option to the add place button within the drop down menu that will take in a string as an option as well, instead of just coordinates. From there resulting places will popup below the search menu and the user will be given an option to possibly add the places.

#### Client Components


###### Client Changes:
![Client Changes](https://github.com/CSU-CS-314-Fall-2022/t18/blob/22ebd46c5f8bb8f120ae53a38b2ff0b693ae9d33/images/findPlacesClient.png)
For this epic, the file addPlaces.js will be changed to also accept a string as an input which will then be used to send a HTTP request to the server to use that string to search through database to get resulting places.
New file sendFindRequest is made in order to send the request for searching the string and receiving the output from the server.
Client will show multiple places in the dropdown in addPlaces in the UI

#### Server Classes
![Server Classes](https://github.com/CSU-CS-314-Fall-2022/t18/blob/main/images/FindPlaceServerDiagram.jpg)

###### Server Changes:
For this epic, the server will add a Find feature and a find Places request schema. It will accept find requests sent from the client. It will create an SQL query (SELECT statement) to send to the database. It will parse the response from the database and use that to build a find response to send to the client. 

The FindRequest.json file will be added to the schemas folder. The MicroServer class will be modified to accept and handle a find request. The ConfigRequest class will be modified to report that the find feature is supported. Two new classes will be added, FindRequest and SQLquery (tentative names). FindRequest will build a response to a find request. SQLquery will build a SQL query and parse the response (it might also handle establishing the connection to the database.