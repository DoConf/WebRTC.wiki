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

