####Create a room

Below script shows how to create a room

    var roomID;
    var createRoom = function(roomname, callback){
      var req = new XMLHttpRequest();
      var url = serverUrl + 'createRoom/';
      var body = {roomname: roomname};

      req.onreadystatechange = function () {
       if (req.readyState === 4) {
         roomID = req.responseText;
         callback(req.responseText);
       }
      };

      req.open('POST', url, true);
      req.setRequestHeader('Content-Type', 'application/json');
      req.send(JSON.stringify(body));

    }

Typical Room Initialization is as follows

    var myroom = DoConf.Room({token:'<token-id>'});

It will create a room object by giving a token-id, which you have received from our API service previously, also it can be retrieved from our API Server. However you need to call a connect function to connect to the room.

Here are few helpful methods

* `myroom.localStreams`   : To retrieve the list of local streams which are available in the room.
* `myroom.remoteStreams`   : To retrieve the list of remote streams which are available in the room.
* `myroom.roomID`         : To know the identifier of the current room object.
* `myroom.state`          : Current state of the room. 0 - disconnected, 1- connecting, 2- connected


####Create Token

A Token is a string that allows you to add a new participant to a determined room.

When you want to add a new participant to a room, you need to create a new token that you will consume in your client side application. To create a token you need to specify a name, a role and room-id for the new participant.

Below Function explains how to create token

    var tokenID;
    var createToken = function(name, role, roomid, callback) {

      var req = new XMLHttpRequest();
      var url = serverUrl + 'createToken/';
      var body = {roomid: roomid, username: name, role: role};

      req.onreadystatechange = function () {
        if (req.readyState === 4) {
          tokenID = req.responseText;
          callback(req.responseText);
        }
      };

      req.open('POST', url, true);
      req.setRequestHeader('Content-Type', 'application/json');
      req.send(JSON.stringify(body));
    };

`roomid` : Room ID which you received from API Server while creating Room.

`username` : Name that identifies the participant

`role` : Indicates the permission given to the user, who is in this room.

###List of Room Functions


| Functions                   | Description                                 |
|-----------------------------|---------------------------------------------|
|[connect()](#connect-room)                   | To connect to the room                      |
|[publish(stream)](#publish-the-local-stream)              | Publish the given stream                    |
|[subscribe(stream)](#subscribe-to-the-remote-stream)            | Subscribe the selected stream               |
|[unsubscribe(stream)](#unsubscribe-from-a-remote-stream)          | Un-Subscribe the given stream               |
|[unpublish(stream)](#unpublish-a-local-stream)            | It unpublish the local stream               |
|[disconnect()](#disconnect-from-room)                 | Get disconnect from the room                |
|[getStreamsByAttribute(name, value)](#get-streams-by-attribute) |Retrieve the list of streams that have the attribute specified by name |bl

####Connect Room

    room.connect();
    room.addEventListener("room-connected", function(event) {
       console.log("Connected!");
    });

The room object must be created with a valid token. Once you connected to the room, it will call "room-connected" event.

####Publish the local stream

    room.publish(localStream);
    room.addEventListener("stream-added", function(event) {
      if (localStream.getID() === event.stream.getID()) {
         console.log("Published!!!");
      }
    });

Also you can set bandwidth while you are publishing the local stream. `maxVideoBW` is a optional parameter where you can set the bandwidth in Kbps.

    room.publish(localStream, {maxVideoBW:300});

However how you can use callback to catch possible issues while publishing the local stream. 
Following is a exemplary code.
 
    room.publish(localStream, {maxVideoBW:300}, function(id, error){
      if (id === undefined){
        console.log("Error publishing stream", error);
      } else {
        console.log("Published stream", id);
      }
    }); 

####Subscribe to the remote stream

The following sample shows how to subscribe video from a room. Note: Before you subscribe the stream, you must be connected to the room with valid credentials.

    room.addEventListener("stream-subscribed", function(streamEvt) {
      console.log("Stream subscribed");
    });
    room.subscribe(stream);

However you have a choice to subscribe either video or audio.

    room.addEventListener("stream-subscribed", function(streamEvt) {
       console.log("Stream subscribed");
    });
    room.subscribe(stream, {audio: true, video: false});

Here is the callback to handle errors while subscribing a stream.

    room.subscribe(stream, {audio: true, video: false}, function(result, error){
      if (result === undefined){
        console.log("Error subscribing to stream", error);
      } else {
        console.log("Stream subscribed!");
      }
    });

####Unsubscribe from a remote stream

When you unsubscribe from the room, it will empty your HTML element as well.

    room.unsubscribe(stream);

Using callback to catch the errors

    room.unsubscribe(stream, function(result, error){
      if (result === undefined){
        console.log("Error unsubscribing", error);
      } else {
        console.log("Stream unsubscribed!");
      }
    });

####Unpublish a local stream

    room.unpublish(localStream);
    room.addEventListener("stream-removed", function(event) {
       if (localStream.getID() === event.stream.getID()) {
          console.log("Unpublished!!!");
       }
    });

Using callback while un-publishing a Stream

    room.unpublish(localStream, function(result, error){
       if (result === undefined){
          console.log("Error unpublishing", error);
       } else {
          console.log("Stream unpublished!");
       }
    });

####Disconnect from Room

    room.addEventListener("room-disconnected", function(roomEvt) {
       console.log("Room Disconnected");
    });
    room.disconnect();

####Get Streams by attribute

Example: following code will return all the streams which are public

    var streams = room.getStreamsByAttribute('type', 'public');
    //streams is an array that contains the stream objects.

###List of Room Events

* `room-connected` : Trigger after room is connected by using `connect()` function
* `room-error`  : Trigger if any error found in a room while connecting.
* `room-disconnected`: Trigger after successfully calling `room.disconnect()` method.
* `stream-added` : Whenever a new stream is added to the room, this event get triggers. So you can have an option to subscribe a video from here.
* `stream-removed` : Trigger whenever a user is disconnected or unpublished from a room.

Code Sample:

    var room = Room({token:"..."});
     room.addEventListener("room-connected", function(evt){...});
     room.addEventListener("room-error", function(evt){...});
     room.addEventListener("room-disconnected", function(evt){...});
     room.addEventListener("stream-added", function(evt){...});
     room.addEventListener("stream-removed", function(evt){...});
    room.connect();
