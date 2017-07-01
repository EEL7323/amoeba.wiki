The server stores all registered students, provides API endpoints to the hardware, and shows a webpage acessible to the students and to the staff for recharging credits and viewing the usage log. 

All the available functions in the API are documented in the page: [https://github.com/EEL7323/amoeba/wiki/API](https://github.com/EEL7323/amoeba/wiki/API)

# Use case diagram
![](https://github.com/EEL7323/amoeba/blob/master/docs/wiki/images/server/Use-case-diagram.png)

# Server Work Breakdown Structure
![](https://github.com/EEL7323/amoeba/blob/master/docs/wiki/images/server/wbs.jpg)


# Database structure
![](https://github.com/EEL7323/amoeba/blob/master/docs/wiki/images/server/database.png)

# Requirements

* Server must be reachable from the local network where the smartphone with the APP and the Embedded System are running;
* Server must be reachable by APP through socket;
* Server must be reachable by Embedded System through socket;
* Server must have server socket enabled (listen mode) to communicate with APP:
  * Receive APP credit purchase request;
  * Receive APP credit view request.
* Server must have server socket enabled (listen mode) to communicate with Embedded System:
  * Receive Embedded System push requests to sync and backup data every minute (1 min).
* Server must retain all user information on a database;
* Server must retain user purchase information on a database:
  * Purchase ID;
  * Data and time of purchase;
  * Purchase value.
* Server must retain user access on the refectory information on a database:
  * Access ID;
  * Data and time of access;
  * Purchase value.
* Server must contain a web login (ID and password) screen to show user current information and , user consumption and purchase reports.
* Server must run a program to manually register new users and to update user information (admin program for UFSC administration).
