## DoConf.Stream

A Stream can be audio, video, and/or data. `DoConf.Stream` helps you to mange the stream the way you want, such as identify the stream, placing the stream in selected placeholder etc...

####Initialize Stream

You need to initialize the stream before you enter into the room. Following code explains how to initialize your local stream.

    var stream = DoConf.Stream({audio:true, video:false, data: true, attributes: {name:'myStream'}});

If you want to share your screen using stream, see the following example:-

    var stream = DoConf.Stream({screen: true, data: true, attributes: {name:'myStream'}});

However you must have a HTTPS (Secured Protocol) Connection to use the screen share. You can download the screen share plugin from our repository. 

If you want to specify the video size, you can include the `videoSize` parameter with the following format, which is in the sample.

    var stream = DoConf.Stream({video: true, audio: true, videoSize: [320, 240, 640, 480]});

Variables in Stream Object

* `stream.showing` : Check Weather stream is locally playing or not.
* `stream.room`    : to know which room is connected.
* `stream.local`   : check weather given stream is local or remote.

###List of Functions in Stream

|Function                               | Description                                     |
|---------------------------------------|-------------------------------------------------|
|[hasAudio()]()                         |Returns `true` or `false` if the stream has Audio|
|[hasVideo()]()                         |Returns `true` or `false` if the stream has Video|
|[hasData()]()                          |Returns `true` or `false` if the stream has Data |
|[init()]()                             |Initialize the local stream                      |
|[close()]()                            |Closes the local stream                          |
|[play(elementID, options)]()           |Start playing Audio or Video in given HTML       |
|[stop()]()                             |Remove the video from HTML Element               |
|[sendData(msg)]()                      |It sends data though the stream to the clients that are subscribed |
|[getAttributes()]()                    |Get the attribute variables stored, when you created the stream |
|[setAttributes()]()                    |Set the new attribute to the local stream, that will be shared across to the room |
|[getVideoFrame()]()                    |Get Bitmap from the Video                        |
|[getVideoFrameURL()]()                 |Gets the URL of a Bitmap from the video          |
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

If the stream is published in a room, this method also un-publish it.

if the stream is playing in div, this method also stop it.
