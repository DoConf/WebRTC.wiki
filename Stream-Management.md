## DoConf.Stream

A Stream can be audio, video, and/or data. `DoConf.Stream` helps you to mange the stream the way you want, such as identifying the stream, placing the stream in selected placeholder etc...

####Initialize Stream

You need to initiate the stream before you enter into the room. Following code explains how to initialize your local stream.

    var stream = DoConf.Stream({audio:true, video:false, data: true, attributes: {name:'myStream'}});

If you want to share your screen using stream, see the following example:-

    var stream = DoConf.Stream({screen: true, data: true, attributes: {name:'myStream'}});

However you must have a HTTPS (Secured Protocol) Connection to use the screen share. You can download the screen share plugin from our repository. 

If you want to specify the video size, you can include the `videoSize` parameter with the following format, which is in the sample.

    var stream = DoConf.Stream({video: true, audio: true, videoSize: [320, 240, 640, 480]});

Variables in Stream Object

* `stream.showing` : Check whether the stream is locally playing or not.
* `stream.room`    : To know which room is connected.
* `stream.local`   : Check whether the given stream is local or remote.

###List of Functions in Stream

|Function                               | Description                                     |
|---------------------------------------|-------------------------------------------------|
|[hasAudio()]()                         |Returns `true` or `false` if the stream has Audio|
|[hasVideo()]()                         |Returns `true` or `false` if the stream has Video|
|[hasData()]()                          |Returns `true` or `false` if the stream has Data |
|[init()]()                             |Initialize the local stream                      |
|[close()]()                            |Closes the local stream                          |
|[play(elementID, options)]()           |Start playing Audio or Video in given HTML       |
|[stop()]()                             |Remove the video from HTML element               |
|[sendData(msg)]()                      |It sends data through the stream to the clients that are subscribed |
|[getAttributes()]()                    |Get the attribute variables stored, when you have created the stream |
|[setAttributes()]()                    |Set the new attribute to the local stream that will be shared across to the room |
|[getVideoFrame()]()                    |Get Bitmap from the video                        |
|[getVideoFrameURL()]()                 |Get the URL of a Bitmap from the video          |
|[updateConfiguration(config, callback)]()  |Update the specification of a Stream         |

####Check Stream Status

You can check if the stream has audio, video and data

    stream.hasAudio();
    stream.hasVideo();
    stream.hasData();

####Initialize the stream

    stream.init();
    stream.addEventListener('access-accepted', function(event) {
      console.log("Access to webcam and microphone granted");
    });
    stream.addEventListener('access-denied', function(event) {
      console.log("Access to webcam and microphone rejected");
    });

####Close a local stream

    stream.close();

It closes a local stream

If the stream has audio or video, it will close the capture of camera and microphone.

If the stream is published in a room, this method also un-publishes it.

if the stream is playing in DIV, this method also stops it.

####Play local stream

    stream.play(elementID);
    //You can optionally hide the volume slider with the `options` argument
    stream.play(elementID, {speaker: false});

    //By default video streams are automatically adapted to the div that contains them. But it sometimes implies that the video will be croped. If you don't want to crop the video you can do like this:
    stream.play(elementID, {crop: false});

####Remove the local stream from HTML

    stream.stop();


####Send Data through the stream

The client can send any JSON serializable message through this function and it will be received through a stream-data event, sent from the stream. So all clients should be previously subscribed to this stream.

    stream.sendData({text:'Hello', timestamp:12321312});


####Get the attributes object

    var stream = DoConf.Stream({audio:true, video:false, data: true, attributes: {name:'myStream', type:'public'}});
 
    var attributes = stream.getAttributes();
    if(attributes.type === 'public') {
       console.log(attributes.name);
    }
    stream.addEventListener("stream-attributes-update", function(evt) {
        var stream = evt.stream;
        // Handle stream attribute event.
    });

####Set the attributes object

Updates `attributes` object in the stream. It can only be used in local streams and the changes will be propagated to the users who are subscribed to such stream. Other users will be notified through a special event called `stream-attributes-update`.

    var stream = Erizo.Stream({audio:true, video:false, data: true, attributes: {name:'myStream', type:'public'}});
 
    var attributes = stream.setAttributes({name: 'myStreamUpdated', type: 'private'});

####Get a frame from the video

The following example gets the image periodically and put it in a canvas.

    var bitmap;
    var canvas = document.createElement('canvas');
    var context = canvas.getContext('2d');
     
    canvas.id = "testCanvas";
    document.body.appendChild(canvas);
     
    setInterval(function() {
 
          bitmap = stream.getVideoFrame();
          canvas.width = bitmap.width;
          canvas.height = bitmap.height;
 
          context.putImageData(bitmap, 0, 0);
 
    }, 100);

####Update the spec of a stream

    var config = {maxVideoBW: 300, maxAudioBW: 300};
 
    stream.updateConfiguration(config, function(result) {
       console.log(result);
    })

