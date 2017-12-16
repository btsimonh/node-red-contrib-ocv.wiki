## node-opencv code snippets:

extracted from use cases pages, and added to.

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

### writing to a video file

to start a file:

>      var FPS = 5;
>      writer = new cv.VideoWriter(filename, 'DIVX', FPS, img.size(), true);    

to write a frame:

(can this be async?  if so, would need to ensure frame order?)

>      writer.writeSync(msg.camera);

to end the file:

>      writer.release();


### encode to jpeg (async):

>    img.toBuffer(function(err, data){});

