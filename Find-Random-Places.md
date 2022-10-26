## Design: Find Random Places

#### User Interface
![user interface changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/c558257a0ee42d2cfcef1c1db2d3bb5f965d0b35/images/InkedFind-Random-Places-UI.jpg)

##### User Interface Changes: 
For this epic, we will be adding an option to the add place button within the drop-down menu that will allow the user to select Random to find a random place. This will be next to the clear query button. It will drop down one place that is randomly found.


#### Client Components
![Client Diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/main/images/Client_Diagram_1_50.jpg)

##### Client Changes:
The changes to be made in this epic are; adding a button to addPlace.js which will set the match string within the find request to "", which will be sent to the server and return a random place which the client will then display and give the user an option to add that place to their trip.

#### Server Classes
![Server Classes changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/main/images/FindRandomServerDiagram.jpg)

##### Server Changes:
The buildResponse function in FindRequest.java will need to be changed to allow for the possibility of a random places request, for which it will call ouputPlaces from accessDB.java using a random string for match and a limit of 1. Additionally, the Database.places function in accessDB,java will need to changed to allow for a single random place to be returned, which will involve calling a new function, buildRandomQuery, which will supply the SQL query for getting the random place.