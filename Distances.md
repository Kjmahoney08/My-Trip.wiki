## Design: Distances

#### User Interface

![user interface changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/c6797f6b136e5ce40b05c82aa8576d49edf6503e/images/Distances.png)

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
