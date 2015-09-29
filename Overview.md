You will use this API to handle connections to rooms and streams in your web applications.

Typical usage consists of: 
* Create Room
* Retrieve Room token
* Make Audio/Video
* Manage Bandwidth
* Event Handling
* Screen Sharing
* Open Source API/References

Here is the main classes of the DoConf library:

| Class Name        | Description                                            |
| ----------------- |:------------------------------------------------------:|
| `DoConf.Stream`     | Provides access to local and remote video, audio and data streams in a Room |
| `DoConf.Room`       | Represents a Room and provides connection, local stream publication and remote stream subscription      |
| `DoConf.Events`     |  A generic Event in the library |

## DoConf.Stream

A Stream can be audio, video, and/or data. DoConf.Stream helps you to mange the stream the way you want, such as identify the stream, placing the stream in selected placeholder etc...


