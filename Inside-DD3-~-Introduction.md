On this page you will find a overview of dd3 internal functioning.
***

## DD3 'body' structure

First come the definition of objects used by dd3, then the initializer, then the launch function.    
Then we define the dd3.on function.    
After this, DD3 calls the initializer to start the init process and then returns.

So reduced to definition, the dd3 body looks like this
```javascript
var dd3 = (function () {

    /*
     * Here come all object definitions
     */
    
    var initializer = (function () { ... })();

    var launch = function () { ... };
    
    dd3.on = function (p, f) { ... };

    initializer();
    
    return _dd3;
});
```

Notice here that the only dd3 function defined outside the `launch` function is the listeners setter `dd3.on` as dd3 needs to provide a way to listen for the 'ready' (and 'fatal') events emitted when respectively dd3 is ready or fails to initialize.

## Step by Step

First dd3 has to initialize by connecting to the peer server and to the signalR server.
Once it's done, dd3 will define all the functions used by dd3.

### Initialization
The initializer is a function result of an auto-executed anonymous function. It can be executed to launch initialization. It contains all the functions called during init time.    
Initialization happens in 5 steps:
* First, dd3 checks needed libraries are all present in the global context. If not, the initialization fails. The function called is `init.checkLibraries`.
* Second, dd3 gets the clientId and deduct the browser position in the cave. The function called is `init.setBrowserConfiguration`.
* Third, dd3 has to connect to the peer server and wait for the answer before going on with the initialization. It will in particular retrieve its peer id. The function called is `init.connectToPeerServer`.
* Fourth, dd3 has to connect to the signalRserver. The function called is `init.connectToSignalRServer`. This function will send some basic information about the browser to the signal server, the most important one being its peer id previously retrieved.
* Finally, dd3 will receive the cave configuration from the signalR server. The function called is `init.getCaveConfiguration`. This function will initialize the cave and browser dimensions as well as the dd3.peer object. Then, this function finishes the initialization by calling `launch` that will define all dd3 functions.

### The 'launch' function
All dd3 functions are created there:
* Global - Local positionning
* Data request and reception from server
* Peer to peer connection, sending and reception
* Objects/transitions reception (from peer)
* Synchronizing
* Watching changes, selections and insertions inside the dom
* Preparing and Sending data to other peers
* Watch, unwatch and filtering functions
* Transitions