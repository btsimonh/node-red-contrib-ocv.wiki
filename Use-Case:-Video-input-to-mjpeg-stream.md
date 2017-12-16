# Outline:
To receive video frames from a camera, and create a MJPEG stream available at a HTTP URL.

# Requirements:
* Read frames from camera.
* Resize (?) frames.
* Encode to JPEG.
* enable stream to be read.

# existing nodes which can contribute to this use case:
https://github.com/bartbutenaers/node-red-contrib-multipart-stream-encoder - various fixes branch

This node by Bart deals with the HTTP multipart streaming aspects of the requirement.

## node-opencv code snippets:
### Read frames from camera.
once, at startup:

`     var vid = new cv.VideoCapture(0);`

`var fps = vid.setFPS(30);`

for each frame to read (async result happens when frame is available):

`     vid.read(function(err, im){ });`

To release the camera at the end:

`     vid.release();`


