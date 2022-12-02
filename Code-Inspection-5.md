**Subject:**

**Meeting:**

The goal of an Inspection is to find defects. We first identify the code we wish to inspect, determine the time we wish to meet, and determine the checklist we will use to find faults in our code during the preparation before the meeting.

# Preparation 
Note the amount of time each person spent reviewing the code in preparation for the meeting.

* Grant, 46 minutes
* Dean Wittich, 40 minutes
* Kaden Mahoney, 35 minutes
* Nathan, 30 minutes
* Shashank, 45 minutes

# Problems 
List each potential defect found in the code during preparation. Discuss them in the meeting. Add a GitHub issue for each defect that requires a modification to the system.

### **file:line**
 * Found by: name, NetID
 * Problem: description
 * Severity: high/medium/low
 * GitHub #:

### **accessDb.java:16-28 & 132**
 * Found by: Shashank, shank007
 * Problem: All tables not queried 
 * Severity: medium
 * GitHub #: 306

### **accessDb.java:16-28 & 132**
 * Found by: grant, grantcs
 * Problem: ALL tables not queried 
 * Severity: medium
 * GitHub #: 306

### **AddPlace.js:249**
 * Found by: Dean W, wittichd
 * Problem: Need to finish up client type and where.
 * Severity: low
 * GitHub #: 433

### **FindRequest.java:23-25**
 * Found by: Kaden, kjm43
 * Problem: when limit is equal to 0, it is set to found messing up the limit value on response.
 * Severity: high
 * GitHub #: 370