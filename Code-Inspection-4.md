**Subject: findRequest.java and accessDb.java**

**Meeting: _October 31st, 2022 @ 10:00am on Teams Meeting_**

The goal of an Inspection is to find defects. We first identify the code we wish to inspect, determine the time we wish to meet, and determine the checklist we will use to find faults in our code during the preparation before the meeting.

# Preparation 
Note the amount of time each person spent reviewing the code in preparation for the meeting.

* Grant, minutes
* Dean Wittich, minutes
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

### **accessDb.java:16-19**
 * Found by: Kaden, kjm43
 * Problem: keys such as id and municipality are not implemented within the joined tables such as continent and country so ID's and municipalities may not be searched as a query.
 * Severity: low
 * GitHub #: 238

### **accessDb.java:132**
 * Found by: Shashank, shank007
 * Problem: Statements for all data from tables not added
 * Severity: low
 * GitHub #: 306

### **accessDb.java:140**
 * Found by: Kaden, kjm43
 * Problem: Query statement only uses "Where world.name LIKE" when it should also include Id and municipality as well for the world data base.
 * Severity: medium
 * GitHub #: 259

### **accessDB:140**
 * Found by: Nathan, nritter8
 * Problem: SELECT statement only matches against world.name, but should also match against world.id, world.municipality, region.name, and country.name
 * Severity: medium
 * GitHub #: