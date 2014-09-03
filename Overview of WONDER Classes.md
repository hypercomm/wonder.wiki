The main WONDER entities to support signalling on-the-fly for conversational services are the following:

The **Identity** represents a user and contains all information needed to support Conversation services including the service endpoint to retrieve the protocol stack (Messaging Stub) that will be used to establish a signalling channel with the Identity domain messaging server. The Identity entity extends the current Identity concept defined in WebRTC specification [25] to support seamless interoperability by using the Signalling on-the-fly mechanism. The MessagingStub implements the protocol Stack used to communicate with a certain Messaging server.

The **Message** is used to exchange all data needed to setup, update and close media and data connection between peers via the Messaging Server. It may also be used for other purposes e.g. presence information management.

The **Conversation** class manages all participants including the setup, update or close of media and data connections.

The **Participant** class handles all operations needed to manage the participation of an Identity (User) in a conversation including the WebRTC PeerConnection functionalities. The Local Participant is associated with the Identity that is using the Browser while the Remote Participant is associated to remote Identities (users) involved in the conversation.

The **Resource** class represents the digital assets that are shared among participants in the conversation including participants’ voice, video, screens, photos, video Clips, music clips, documents, etc. These assets are usually managed by the Participant that owns it. For local participants assets are sent (e.g. WebRTC outgoing stream tracks) while for remote participants assets are received (e.g. WebRTC incoming stream tracks). Some Resource types like Chat are not managed by a Participant but by the Conversation.

The **Data Codec** is used by Resources that are shared on top of the Data Channel, like file sharing and Textual Chat, to decode and encode the data in a consistent way by all the peers. The Data Codec may also be downloaded on-the-fly by the peers.

![Main WONDER Classes](https://github.com/hypercomm/wonder/raw/master/docs/images/Main%20WONDER%20Classes.png)

**Main WONDER Classes**

![Overview and dependencies of the Main WONDER API classes](https://github.com/hypercomm/wonder/raw/master/docs/images/Overview%20and%20dependencies%20of%20the%20Main%20WONDER%20API%20classes.png)

**Overview and dependencies of the Main API classes**

The above figure shows a general overview of the main WONDER classes and their dependencies. Logically, the API can be separated into two main layers – the basic Core layer on the bottom and an Conversation layer on top of it. These layers and the API classes belonging to them are highlighted in the figure.

## Core layer
This layer includes all classes implementing the basic interoperability concepts of WONDER as described [here](Signalling-On-the-Fly). This includes especially the mechanisms for on-the-fly loading of signalling libraries to exchange messages between different domains.

The core layer provides full support for the WONDER interoperability paradigms either for new applications or for the enhancement of already existing applications.

### Identity class
The Identity represents a user and contains all information needed to support Conversation services including the service endpoint to retrieve the protocol stack (Messaging Stub) that will be used to establish a signalling channel with the Identity domain messaging server. 
The Identity resolve() method downloads a messaging stub and keeps a reference to it in a local attribute, if not already done before. That means the download will only be performed once. 

### IdP class
The IdP is a basic implementation of an identity provider. Its main purpose is to create and maintain Identities and their relation to the corresponding MessagingStubs. The IdP is a singleton object, i.e. there is always just one instance of it.

### MessagingStub 
The MessagingStub implements the protocol Stack used to communicate with a certain Messaging server. It defines a set of methods that must be implemented in order to support a new domain:

```
connect()
Creates the connection, connects to the server and establish the callback to the listeners on new message. 

disconnect()
Disconnects from the server. 

sendMessage(message)
Sends the specified message. 
```

### Message 
This class is a data-holder for all messages that are sent between the domains.
Each message is comprised by a Header and a Body. The following Message Header attributes are defined:
			
```
type			Type of the Message 
from			Sender of the message
to				Recipients of the message
context			ID of the conversation.
```

The following Message Types are defined:

```
INVITATION			Message to invite a peer to a conversation.
ACCEPTED			Answer for conversation accepted.
CONNECTIVITY_CANDIDATE	Message contains ICE connectivity candidate
NOT_ACCEPTED			Answer for conversation not accepted.
BYE					Message to finish the communication with a peer
UPDATE				Message to Update conversation by adding or removing a Resource
UPDATED				Answer to Message UPDATE
```

The Message body will depend on the Message Type, e.g. the Invitation messages body will contain:
			
```
connectionDescription		SDP 
hosting					The peer that provides the Message Server
datacodecs				In case DataChannel based resources are shared
```

### MessageFactory 
This class creates WONDER-compliant messages. 

## Conversation layer
The application support layer provides developers with a high-level API that encapsulates a lot of the complex functionalities required for WebRTC communication apps. This includes a full encapsulation of the complex WebRTC and RTCPeerConnection specific coding as well as for the establishment of multi-party communication sessions.
The goal of this support layer is to allow very fast implementation of WONDER apps without deeper knowledge of the complex underlying technology.

### Conversation 
The Conversation class manages all participants including the setup, update or close of media and data connections.

### Participant 
The Participant class handles all operations needed to manage the participation of an Identity (User) in a conversation including the WebRTC PeerConnection functionalities. The Local Participant is associated with the Identity that is using the Browser while the Remote Participant is associated to remote Identities (users) involved in the conversation.

### Resource 
The Resource class represents the digital assets that are shared among participants in the conversation. Resource examples are: voice captured by a local microphone, video captured by a local camera, file shared in the conversation, etc. Resources shared on top of a Data Channel a Data Codec must be defined.

### Data Codec 
The Data Codec Class handles all the operations needed to manage a codec used in a conversation. This codec is used for Data connections with WebRTC Datachannels, used for chat, filesharing, etc.

### Data Broker 
The DataBroker Class handles all the operations to choose the right Data Codecs and the channels to send, receive and handle messages related to the Data Channel.