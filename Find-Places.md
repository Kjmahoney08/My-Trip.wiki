## Design: Distances

#### User Interface

User Interface Changes: 
* Add cumulative distance covered at each leg
* Add distance between two legs
* Add total trip distance

Note: We decided to put the distances outside the map for clarity.


#### Client Components

* Add a feature that enables the client component to send an HTTP POST request to the server and receive/parse the HTTP response. 



#### Server Classes

* Server parses the HTTP request, calculates the distance, and generates an HTTP response.
* We will change server classes as required while implementing distance calculation.
