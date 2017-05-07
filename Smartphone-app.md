

# Requirements
* App must be running on an Android-like smartphone;
* Smartphone must be connected to the same local network as the Embedded System is or be reachable from other networks;
* APP must reach Embedded System through socket;
* APP must reach Server through socket;
* APP must have client socket enabled to communicate with Embedded System and Server:
  * Request generated code to Embedded System to allow entrance;
  * Send entrance code validation result to Embedded System;
  * Buy credits from Server;
  * View credits from Server;
  * Request total number of people in refectory to Embedded System every minute (1 min);
  * Request generated code to Embedded System to allow exit;
  * Send exit code validation result to Embedded System;
  * In the entrance, after entrance code validation, APP will show a welcome message. If credits are insufficient, show credit information passed by Embedded System;
  * In the exit, after entrance code validation, APP will show a good bye message;
