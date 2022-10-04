## Design: Distances

#### User Interface

![user interface changes diagram](https://github.com/CSU-CS-314-Fall-2022/t18/blob/3ad4cc7c2bec85ad62417a61ab0843ffc1b974e7/images/T18-distances-redesignv2.jpg)

User Interface Changes: 
* Add cumulative distance covered at each leg
* Add distance between two legs
* Add total trip distance

#### Client Components

* Add a feature that enables the client component to send an HTTP POST request to the server and receive/parse the HTTP response. 
* Add a feature that refreshes with every new or removed place.

#### Server Classes

* Server parses the HTTP request, calculates the distance, and generates an HTTP response.
* We will change server classes as required while implementing distance calculation.
