WONDER environment is very simple. All you need is:

1. setup your own Messaging Server like [vert.x WONDER server](https://github.com/hypercomm/vertx).
1. setup an Apache server to work as an [IDP server](https://github.com/hypercomm/wonder/tree/master/src/idp_php)
1. setup an Application Server from where you retrieve [WONDER Applications](https://github.com/hypercomm/wonder/tree/master/src/apps/web) and [Messaging stubs](https://github.com/hypercomm/wonder/tree/master/src/stubs). You may use the same Apache server that also works as an IDP Server.
1. Configure the address from where the Messaging Stub is downloaded in the IDP data domain files. Example:
```javascript

            "messagingStubURL": "http://yourdomain/path/MessagingStub_PTIN.js",//Address to be configured
```

1. Configure the Messaging Server address in the messaging stub. Example from MessagingStub_PTIN.js:

```javascript
	this.eventbus = new vertx.EventBus('http://yourdomain/eventbus'); // Vert.x Messaging Server address to be configured

```

1. Configure the IDP options in the WONDER library:

```javascript
// Default IDP options, if nothing is given on application layer
// points to simple domain-based idp 
var idp_options = 
	{
		protocol : "http", 
		domain : "yourdomain", // to be configured
		port : 'yourport', //to be configured
		path: "/idp/index.php?jsonp=returnIdentity&filter_rtcIdentity=" //to be configured
	};

```

