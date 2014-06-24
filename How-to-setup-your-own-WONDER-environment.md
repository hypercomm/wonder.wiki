WONDER environment is very simple. All you need is:

1. setup your own Messaging Server like [vert.x WONDER server](https://github.com/hypercomm/vertx).
1. setup an Apache server to work as an [IDP server](https://github.com/hypercomm/wonder/tree/master/src/idp_php)
1. setup an Application Server from where you retrieve [WONDER Applications](https://github.com/hypercomm/wonder/tree/master/src/apps/web) and [Messaging stubs](https://github.com/hypercomm/wonder/tree/master/src/stubs). You may use the same Apache server that also works as an IDP Server.
1. Configure the address from where the Messaging Stub is downloaded in the IDP data domain files. Example:
```
{
    "offset": 0,
    "rows": [
        {
            "_id": "0c4c51b1-3021-44a7-3333-8093b7d1a7e5",
            "rtcIdentity": "steffen@vertx.wonder",
            "notificationAddress": "",
            "messagingAddress": "steffen@vertx.wonder",
            "password": "",
            "url_pub": "steffen@vertx.wonder",
            "photo": "",
            "group": "",
            "mygroup": "private.steffen@MiguelDomain.com",
            "sip_address": "miguel",
            "sip_server": "miguel",
            "terminals": [],
            "email": "miguel",
            "messagingStubURL": "http://yourdomain/path/MessagingStub_PTIN.js",//Address to be configured
            "call_history": [],
            "links": [],
            "subscribed_serv": [
                {
                    "id": "video"
                },
                {
                    "id": "voice"
                },
                {
                    "id": "chat"
                },
                {
                    "id": "presence"
                }
            ]
        }
    ],
    "total_rows": 1,
    "query": {
        "rtcIdentity": "steffen@MiguelDomain.com"
    },
    "millis": 0
}
```

1. Configure the Messaging Server address in the messaging stub. Example from PTIN_MessagingStub.js:

```
	this.eventbus = new vertx.EventBus('http://yourdomain/eventbus'); // Vert.x Messaging Server address to be configured

```

1. Configure the IDP options in the WONDER library:

```
// Default IDP options, if nothing is given on application layer
// points to simple domain-based idp 
var idp_options = 
	{
		protocol : "http", 
		domain : "yourdomain", // to be configured
		port : '4040', //to be configured
		path: "/idp/index.php?jsonp=returnIdentity&filter_rtcIdentity=" //to be configured
	};

```

