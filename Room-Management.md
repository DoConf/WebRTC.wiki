##Create a room

Below script shows how to create a room

    var createRoom = function(roomname, callback){
      var req = new XMLHttpRequest();
      var url = serverUrl + 'createRoom/';
      var body = {roomname: roomname};

      req.onreadystatechange = function () {
       if (req.readyState === 4) {
         callback(req.responseText);
       }
      };

      req.open('POST', url, true);
      req.setRequestHeader('Content-Type', 'application/json');
      req.send(JSON.stringify(body));

    }

Typical Room Initialization is as follows

    var room = DoConf.Room({token:'<token-id>'});

It will create the room object by giving the token, which you received from our service, also it can be retrieved from our API Server. However you need to call connect function to connect to the room.

Below Function explains how to create token

    var createToken = function(userName, role,roomname, callback) {

      var req = new XMLHttpRequest();
      var url = serverUrl + 'createToken/';
      var body = {roomname: roomname, username: userName, role: role};

      req.onreadystatechange = function () {
        if (req.readyState === 4) {
          callback(req.responseText);
        }
      };

      req.open('POST', url, true);
      req.setRequestHeader('Content-Type', 'application/json');
      req.send(JSON.stringify(body));
    };

