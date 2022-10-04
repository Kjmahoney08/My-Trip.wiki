## Design: Distances

#### User Interface
![user interface changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/ddcb726c092c4eb5f5249651c3c86f04f4e4c5c2/images/T18-Find-Place-UI.jpg)

##### User Interface Changes: 
For this epic we will be adding a option to the add place button within the drop down menu that will take in a string as an option as well, instead of just coordinates. From there resulting places will popup below the search menu and the user will be given an option to possibly add the places.

#### Client Components


###### Client Changes:
For this epic, the file addPlaces.js will be changed to also accept a string as an input which will then be used to send a HTTP request to the server to use that string to search through database to get resulting places.

#### Server Classes

###### Server Changes:
For this epic, the server will add a Find feature and a find Places request to take in find requests sent from the client to the search through the database and send the appropriate response containing the corresponding places. 


