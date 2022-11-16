## Design: Find by Type and Country

#### User Interface
![user interface changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/a45cde53155df2a55212fdc62d8f127626bdec1e/images/Find-by-Type-and-Country-UI.jpg)

##### User Interface Changes: 

For this epic, we will be adding two options to the add-place button within the drop-down menu. The first feature we will add is a new text entry box for the user to input the country in which they wish to search. The second feature will be a drop-down menu that allows the user to specify what type of place they are looking for. The user can choose balloon port, airport, heliport, other, and none. This will allow the user to have a more refined search experience in which they can get more accurate results.


#### Client Components
![Client Components changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/main/images/FindByTypeClientDiagram.jpg)

##### Client Changes:

The getFindRequest function of FindRequest.js will need to be changed to accept the type and where parameters. Additionally, the type dropdown and location textbox will need to feed their input to the verifyQueryString function to be used for making a find request.


#### Server Classes
![Server class changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/main/images/Type_and_where_server_50.jpg)


###### Server Changes:
The server will take in the request with an identified type and/or where value as long with it, in the findrequest file the type and where strings will be parsed by the buidlResponse() method to then be sent to the acessDb.java file where it will be used to create a new query statment for the data base to gather data points with the desired extra measures.

