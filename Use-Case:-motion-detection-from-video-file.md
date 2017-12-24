# Outline:
To read video frames from a file, and create a video file containing highlighted areas where motion is detected .

# Requirements:
* Read frames from file.
* Resize (?) frames.
* detect motion.
* draw on original frame.
* write frames to video file.
* frames should be written in order.

# existing nodes which can contribute to this use case:

## node-opencv code snippets:
### Read frames from file.
once, at startup (check???):

`     var vid = new cv.VideoCapture(filename);`

for each frame to read (async result happens when frame is available):

`     vid.read(function(err, im){ });`

To release the reader at the end:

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

### write frames to file:

at start:

>    writer = new cv.VideoWriter(filename, 'DIVX', FPS, im.size(), true);    

for each frame:

>    writer.writeSync(im);  // TODO add async version

at end:

>    writer.release();

## challenges

### frame order
It is possible for any of the async processes to deliver out of order results.  The bgsubtractor and final output require  original frame order.

### number of async operations in progress

because the video reader could read much faster than we can process, there must be a trigger to read the next frame which would depend upon how many async operations we wish to be in progress.
e.g. if we wished to run at 1 CPU core occupied, then we may wish to only have one async operation in progress.
If we are happy to run at 4 CPU cores occupied, then we may wish to have 4 async operations in progress.
If we are happy to run using all CPU resources, we may allow more....

### sharing CPU/memory with other ongoing processes.

If we wished to run such a flow at the same time as processing live video, we may want to run the async processing at a lower thread priority, always allowing the live video stream to get it's CPU slices.  Not sure if this is easily possible in V8/NAN; certainly would need modifications to node-opencv to pass in priorities.





