WONDER environment is very simple. All you need is:

1. setup your own Messaging Server like [vert.x WONDER server](https://github.com/hypercomm/vertx).
1. setup an Apache server to work as an [IDP server](https://github.com/hypercomm/wonder/tree/master/src/idp_php)
1. setup an Application Server from where you retrieve [WONDER Applications](https://github.com/hypercomm/wonder/tree/master/src/apps/web) and [Messaging stubs](https://github.com/hypercomm/wonder/tree/master/src/stubs). You may use the same Apache server that also works as an IDP Server.
