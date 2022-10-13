**Subject: _DistanceRequest.java and GreatCircleDistance.java_**

**Meeting: _October 12th, 2022 @ 4:30pm on Teams Meeting_**

The goal of an Inspection is to find defects. We first identify the code we wish to inspect, determine the time we wish to meet, and determine the checklist we will use to find faults in our code during the preparation before the meeting.

# Preparation 
Note the amount of time each person spent reviewing the code in preparation for the meeting.

* Grant, 60 minutes
* Dean Wittich, 60 minutes
* Kaden Mahoney, 60 minutes
* Nathan, 60 minutes
* Shashank, 60 minutes

# Problems 
List each potential defect found in the code during preparation. Discuss them in the meeting. Add a GitHub issue for each defect that requires a modification to the system.

### **file:line**
 * Found by: name, NetID
 * Problem: description
 * Severity: high/medium/low
 * GitHub #:

### **GreatCircleDistance:not sure where this would be implemented?**
 * Found by: grantcs
 * Problem: We cannot show distances less than a mile. Everything below 1 mile is zero, which makes the app pretty much useless for small distances. we cant, fix this currently due to product specifications 
 * Severity: low
 * GitHub #: n/a

### **Itinerary.js:30**
 * Found by: Nathan, nritter8
 * Problem: At the time of the final Sprint 2 release, the total distance for a trip was not being displayed
 * Severity: medium (resolved)
 * GitHub #: 173

### **GreatCircleDistance.java:43-44**
 * Found by: Nathan, nritter8
 * Problem: the maximum and minimum latitudes and longitudes should probably be constants instead of local variables
 * Severity: low
 * GitHub #: 246

### **GreatCircleDistance.java:25**
 * Found by: Nathan, nritter8
 * Problem: calculateDistance uses a direct long conversion rather than rounding before the conversion
 * Severity: high
 * GitHub #: 244

### **usePlaces.test.js:134**
 * Found by: Dean Wittich, wittichd
 * Problem: We need to work on increasing the test coverage of our new distance implementation on the client side.
 * Severity: low
 * GitHub #: 247

### **usePlaces.js:23**
 * Found by: Dean Wittich, wittichd
 * Problem: refreshDistances does not get called when a file is uploaded, we need to switch it to update when usePlaces is called. (resolved)
 * Severity: medium, as this is important for Distances but doesn't break other parts of Distances.
 * GitHub #: 215

### **DistanceRequest.java:33**
 * Found by: Kaden, kjm43
 * Problem: line 33 is an if statement that doesn't have any functionality, not clean code
 * Severity: low
 * GitHub #: 70

### **GreatCircleDistance.java: 43-44**
 *Found by: Kaden, kjm43
 * Problem: Variables that never change aren't set to const running the risk of accidentally being changed.
 * Severity: low
 * GitHub #: 105

### **usePlaces.js:51**
 * Found by: Shashank, shank007
 * Problem: append does not append the coordinates of loaded files. (resolved)
 * Severity: medium
 * GitHub #: 215

### **accessDb.java:17,22**
 * Found by: Shashank, shank007
 * Problem: No try-catch statements in outputPlaces and getFoundCount functions.
 * Severity: low
 * GitHub #: 250


