# Outline:
To receive video frames from a camera, and create a MJPEG stream available at a HTTP URL containing highlighted areas where motion is detected .

# Requirements:
* Read frames from camera.
* Resize (?) frames.
* detect motion.
* draw on original frame.
* Encode to JPEG.
* enable stream to be read.
* frames should be sent in order.
* WILL benefit from smoothing delivery time at output.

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

### resize:

`    img.resize(width, height, function(err, img){});`

### detect motion:

at start:

`    bg = cv.BackgroundSubtractor.createMOG2();`

for each image - must be presented in order.  Async callback of a monochrome image representing difference between input and background.

`    bg.apply(img, function(err, mat){});`

assumed required at end:

`    bg.release();`

### find contours in monchrome img:

currently synchronous.

`var cnts = msg.out.findContours(cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE);`

sorting contours based on area:

>     var areas = [];
>     for (var c = 0; c < numcnts; c++){
>         var area = { area:msg.cnts.area(c), index:c };
>         areas.push(area);
>     }
>     var fn = function(a, b){
>         return (b.area - a.area);
>     }
>     areas.sort(fn);

### drawing on image:

>     var bounding = cnts.boundingRect(c);
>     img.rectangle([bounding.x*scalex, bounding.y*scaley], [bounding.width*scalex, bounding.height*scaley], [0, 0, 255], 2);

### encode to jpeg (async):

>    img.toBuffer(function(err, data){});

## challenges

### frame order
It is possible for any of the async processes to deliver out of order results.  The bgsubtractor and final output require  original frame order.

### frame timing on output
because of Nodejs GC operations, frame input timing can vary, but each operation time can vary according to CPU load.  In this more complex case, the variations are significant, and consideration must be made of the possibilities around smoothing the delivery of the final jpeg images.

Processing times for various operations can vary according to what is found in the image; 
