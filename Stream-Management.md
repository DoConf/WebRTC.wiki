## DoConf.Stream

A Stream can be audio, video, and/or data. `DoConf.Stream` helps you to mange the stream the way you want, such as identify the stream, placing the stream in selected placeholder etc...

####Initialize Stream

You need to initialize the stream before you enter into the room. Following code explains how to initialize your local stream.

    var stream = DoConf.Stream({audio:true, video:false, data: true, attributes: {name:'myStream'}});

