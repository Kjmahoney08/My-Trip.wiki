## Design: Distance Units

#### User Interface

![DistanceUnit](https://github.com/CSU-CS-314-Fall-2022/t18/blob/c6797f6b136e5ce40b05c82aa8576d49edf6503e/images/DistancesUnit.png)

* Add a new option to change units in the drop-down menu
* Add an option of choosing miles, kilometers, or custom.
* Add a new dialog for the custom unit.

#### Client Components

* Add a feature that stores the user's choice of distance and units across sessions.


#### Server Classes

* Server parses the HTTP request, calculates the radius in the desired unit and generates a HTTP response.
* We will change server classes as required while implementing distance unit calculation.


