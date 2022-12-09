You can use the "decodebin" element to automatically select the right elements to get a working pipeline.
Play any supported video format with video and audio output. Threads are used automatically:

`gst-launch-1.0 filesrc location=videofile ! decodebin name=decoder`
`decoder. ! queue ! audioconvert ! audioresample ! osssink`
`decoder. ! videoconvert ! xvimagesink`

To make the above even easier, you can use the playbin element:

`gst-launch-1.0 playbin uri=<file:///home/joe/foo.avi>`

https://gstreamer.freedesktop.org/documentation/tools/gst-launch.html?gi-language=c#automatic-linking