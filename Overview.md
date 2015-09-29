You will use this API to handle connections to rooms and streams in your web applications.

Typical usage consists of: 
* Create Room
* Retrieve Room token
* Make Audio/Video
* Manage Bandwidth
* Event Handling
* Screen Sharing
* Open Source API/References

## How to Authenticate to DoConf API Server

Below is a sample program that explains how to log-in to our server.

    serverUrl = 'https://webrtc.doconf.com/';
    authorize = function() {
      var req = new XMLHttpRequest();
      var url = serverUrl + 'authorize/';
      var body = {superserviceID: '<unique_service_code>', superserviceKey: '<your_password>'};
      req.open('POST', url, true);
      req.setRequestHeader('Content-Type', 'application/json');
      req.send(JSON.stringify(body));
    };


##DoConf Classes
Here is the main classes of the DoConf library:

| Class Name        | Description                                            |
| ----------------- |:------------------------------------------------------:|
| `DoConf.Stream`     | Provides access to local and remote video, audio and data streams in a Room |
| `DoConf.Room`       | Represents a Room and provides connection, local stream publication and remote stream subscription      |
| `DoConf.Events`     |  A generic Event in the library |

## DoConf.Stream

A Stream can be audio, video, and/or data. DoConf.Stream helps you to mange the stream the way you want, such as identify the stream, placing the stream in selected placeholder etc...


