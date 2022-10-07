**Subject: _file/methods/line range to review for meeting_**

**Meeting: _date/time/location of team meeting_**

The goal of an Inspection is to find defects. We first identify the code we wish to inspect, determine the time we wish to meet, and determine the checklist we will use to find faults in our code during the preparation before the meeting.

# Preparation 
Note the amount of time each person spent reviewing the code in preparation for the meeting.

* Grant, 60 minutes
* Dean Wittich, 60 minutes
* name, minutes
* name, minutes
* name, minutes

# Problems 
List each potential defect found in the code during preparation. Discuss them in the meeting. Add a GitHub issue for each defect that requires a modification to the system.

### **file:line**
 * Found by: name, NetID
 * Problem: description
 * Severity: high/medium/low
 * GitHub #:

### **usePlaces.test.js:134**
 * Found by: Dean Wittich, wittichd
 * Problem: We need to work on increasing the test coverage of our new distance implementation on the client side.
 * Severity: low
 * GitHub #: dwitti

### **usePlaces.js:23**
 * Found by: Dean Wittich, wittichd
 * Problem: refreshDistances does not get called when a file is uploaded, we need to switch it to update when usePlaces is called.
 * Severity: medium, as this is important for Distances but doesn't break other parts of Distances.
 * GitHub #: dwitti

### **GreatCircleDistance:not sure where this would be implemented?**
 * Found by: grantcs
 * Problem: We cannot show distances less than a mile. Everything below 1 mile is zero, which makes the app pretty much useless for small distances.
 * Severity: low
 * GitHub #: Grant-Sinclair