A Messaging Stub for a certain domain acts as the “glue” between the WONDER messages and the message-format and signalling protocol of a certain domain. It implements the domain specific part of the signalling. The overall concept is that applications just deal with the specified WONDER messages and don’t need to care about the details of signalling.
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