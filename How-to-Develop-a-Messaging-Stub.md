A [Messaging Stub](Overview-of-WONDER-Classes#messagingstub) for a certain domain acts as the “glue” between the WONDER messages and the message-format and signalling protocol of a certain domain. It implements the domain specific part of the signalling. The overall concept is that applications just deal with the specified WONDER messages and don’t need to care about the details of signalling.
The main translation job shall be done by the implementation of the MessagingStubs. There are 3 methods that a developer has to implement.

```
function MessagingStub_Domain() {
}

MessagingStub_Domain.prototype.connect = 
function(ownRtcIdentity, credentials, callbackFunction) {
// …
};

MessagingStub.prototype.sendMessage = function(message) {
	// …
};

MessagingStub.prototype.disconnect = function() {
	// …
};
```
### Naming convention for MessagingStubs
MessagingStubs are subject for on-the-fly download and dynamic instantiation during runtime of the WONDER communication application.
In order to allow the identification of the Javascript object that implements the stub for a certain domain after the corresponding piece of code has been downloaded, the MessagingStub implementation MUST adhere to the following naming convention.
Each MessagingStub is identified by a unique download URL, for instance https://domain_host:port/wonder/stubs/MessagingStub_SimpleWebSocket.js. The Convention is that the Javascript object that implements the stub MUST be named according to the file-name part of the download url without the trailing “.js”.
That means, the name of the MessagingStub for the download URL above must be “MessagingStub_SimpleWebSocket”.

### The connect() method

With the connect method, the stub implements the special means to connect to the MessagingServer of the corresponding application domain. This depends on the signalling protocol for the domain, which is a domain internal agreement between the MessagingServer and –stub.
The first parameter is an rtcIdentity, which is a URI indicating the identity of the User that is currently running the application in the browser.
The attached code shows an example of a connect() method for a simple WebSocket based domain. This example does not perform any special authentication/authorization mechanism. In case that more security is required, the credentials can be passed from the application as second parameter. 
Furthermore also the “translation” of the WONDER-messages into the domain specific messages and back is very simple in this example. The WONDER-message is just wrapped into the “body” field of the surrounding JSON. In case of more complex domain protocols, this needs more special and complex coding.

Because network actions take a certain amount of time and are performed asynchronously, the connect method is callback-based. The 3rd parameter is the callback that will be invoked, if the connect method finished. 
The developer MUST ensure, that a second invocation of connect() on an already connected stub returns immediately and does not cause a second connection to be established.

```
MessagingStub_SimpleWebSocket.prototype.connect = function(ownRtcIdentity, credentials, callbackFunction) {

	if (this.websocket) {
		console.log("Websocket connection already opened");
		callbackFunction();
		return;
	}
	this.websocket = new WebSocket(“ws://host:port");

	this.websocket.onopen = function() {
		var message = new Object();
		message.type = "login";
		message.from = ownRtcIdentity;
		socket.send(JSON.stringify(message));
		callbackFunction();
	};

	this.websocket.onerror = function() {
		console.log("Websocket connection error");
	};
	this.websocket.onclose = function() {
		console.log("Websocket connection closed");
	};

	var that = this;
	this.websocket.onmessage = function(full_message) {
/* Extract the WONDER-message from the domain specific protocol. Just 
takes the “body” part of the received message as WONDER-content.*/
		var message = JSON.parse(full_message.data).body;
        
/* Use the Idp to create Identity objects from the string 
representations in the from and to fields of the Wonder message. */
		Idp.getInstance().createIdentity(message.from, function(identity) {
			message.from = identity;

			Idp.getInstance().createIdentities(message.to, 
				function(identityArr) {
				message.to = identityArr;
// forward the message to main API message chain
				that.baseStub.deliverMessage(message);
			});
		});
	};
```

### The sendMessage() method

The sendMessage() method plays a central role. All outgoing messages must be translated to the domain specific protocol and then be send via the connectivity that was established in the connect() method before.

```
MessagingStub_SimpleWebSocket.prototype.sendMessage = function (message) {
    /* Here, the very simple “translation”/wrapping into the domain specific 
	message format happens. The WONDER message is just put to the body-field of 
	the surrounding full_message.*/ 
    var full_message = new Object();
    full_message.type = "message";
    full_message.body = message;
    
    /* From and To Identities are changed into strings containing rtcIdentities */
    message.from = message.from.rtcIdentity;
    if (message.to instanceof Array) {
        message.to.every(function (element, index, array) {
            array[index] = element.rtcIdentity;
        });
        full_message.to = message.to[0];
    } else {
        message.to = new Array(message.to.rtcIdentity);
        full_message.to = message.to[0];
    }
    // send via the websocket that was established in connect()
    this.websocket.send(JSON.stringify(full_message));
};
```
### The disconnect() method

The disconnect() method is for closing and cleaning up the communication channel that was established in the connect() method before. Any signalling that is potentially required by the MessagingServer of the certain domain to cleanly shutdown the communication should be done here.
For our simple Websocket example the simplest implementation is to just close the Websocket as shown in the attached example.

```
MessagingStub_SimpleWebSocket.prototype.disconnect = function() {
	this.websocket.close();
	this.websocket = null;
};
```
