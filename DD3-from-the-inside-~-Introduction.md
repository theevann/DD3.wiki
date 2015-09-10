On this page you will find a overview of dd3 internal functioning.
***

First dd3 has to initialize by connecting to the peer server and to the signalR server.
Once it's done, dd3 will define all the functions used by dd3.

## Initialization
The initializer is a function result of an auto-executed anonymous function. It can be executed to launch initialization. It contains all the functions called during init time.    
Initialization happens in 5 steps:
* First, dd3 checks all needed libraries all present in the global context. If not, the initialization fails. The function called is `init.checkLibraries`
* Second, dd3 gets the clientId and deduct the browser position in the cave. The function called is `init.setBrowserConfiguration`.
* Third, . The function called is `init.setBrowserConfiguration`.