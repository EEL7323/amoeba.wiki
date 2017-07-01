The embedded system uses Raspberry Pi to communicate to the server, read and use credits from the user, and recharge user cards.

# Class Diagram
IMAGE HERE

# Class conexaoServidor
| Nome | Descrição | Entrada | Retorno |
| --- | --- | --- | --- |
| verificaCarteirinha | Verifica se existe alguma ação pendente para a carteirinha | string carteirinha | int: 0 se não tiver crédito pendente, senão retorna o número de passes à serem recarregados |


# Requirements
* Embedded System must be connected to the same local network as the smartphone is or be reachable from other networks;
* Embedded System must be reachable by APP through socket;
* Embedded System must reach Server through socket;
* Embedded System must have client socket enabled to communicate with Server:
  * Sync and backup data in Server through socket, pushing user information each minute (1 min) through socket;
* Embedded System must have server socket enabled (listen mode) to communicated with APP:
  * Receive APP entrance code generation request;
  * Receive APP entrance code validation result;
  * Receive APP total number of people in refectory request;
  * Receive APP exit code generation request;
  * Receive APP exit code validation result;
* Embedded system will be responsible to validate user credit information to allow or not entrance to the refectory:
  * If entrance is allowed, send OK to APP;
  * If entrance is not allowed, send credit information to APP.
* Embedded System will show allowed entrance by lighting an LED up;
* Embedded System will know if user is inside of the refectory by turning a switch from OFF to ON then from ON to OFF state: OFF -> ON -> OFF;
* Embedded System will show allowed exit by lighting an LED up;
* Embedded System will know if user is out of the refectory by turning a switch from OFF to ON then from ON to OFF state: OFF -> ON -> OFF;
* Embedded System must store all user information data in a doubly linked data structure:
  * User ID (UFSC registration);
  * User complete name;
  * User password;
  * Remaining credits.
* During push requests, Embedded System will receive only new users information or registered users changed information:
* If it is a new user, place user in the last position of the data structure;
* If it is a registered user, update user information.
