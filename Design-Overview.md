# General thoughts

We wish the node set to be usable easily, without detailed knowledge of the internals being required.

To strive for this goal, the users should be able to do what they desire by _wiring_ in node-red, with the behavior appearing logical and matching what they might expect from other general NR nodes.

With the challenges of frame order, timing and memory in the use of node-opencv and general video processing, it may not be possible or desirable to place the node-opencv mat images directly in messages; so under the hood the frame and image storage may be complex.

In addition to enabling users to make simple use of opencv in NR, we wish to enable more advanced usage of node-opencv.  To this end, the internal workings will need to documented and explained, with examples of how to access things from a NR function node;  we can't expect to produce all the node-opencv functionality in simple to use NR nodes, and won't be able to anticipate more advanced requirements.

As use cases emerge, we would hope for contributions of enhancements to enable them, or additional nodes as required.

The design of the image and frame storage is paramount to the success of the above.

# frame and image storage

## frames

A frame of video, for the purposes of our processing, is a container which connects data related to a point in time.

A frame could contain multiple images - e.g. the original video, a resized version, a difference from the background.

A frame could also contain related other data - e.g. contours found, features extracted, etc.

## images

Images in OpenCV are stores in a Matrix object.

A Matrix object in raw OpenCV is just data storage.  It can represent an image, monochrome, RGB, RGBA.  It can also represent raw data, e.g. jpeg data.

# Async processing of data

By the use of Async processing, we can occupy the full capability of the CPU.

Async processes could be started against multiple images at the same time, and from any frame stored in the system.

In most cases images from frames can be processed in any order.  In some cases they must be processed in the order the frames came in.

Async processing also means that even if two processes started in frame order, they may not complete in frame order.

The result of this is that messages flowing in a NR flow may not be in frame order, unless deliberately forced to be so.  However, enforcing frame order at every message transfer reduces efficiency and increases storage.

So the challenge is to have the users easily understand that the messages flowing may not be in order, and how this may affect what they are trying to achieve.  Or to hide it all from them, and make it so that it does not matter to them that the messages are not ordered.

## Async and frames

If the system stores frames for a flow, then any one frame could be at one of a variety of stages of 'completeness'.

Each process performed on a frame will do a combination of the following:

* Add data to the frame
* Remove data from a frame - mat.release() called if an image.
* Modify data in a frame - e.g. drawing onto a frame.

Because processing may be asynchronous, some care must be taken with certain operations.  In general, Async operations in node-opencv should be safe from the removal of data which they are working on (by incrementing the mat reference at time of call).  Modification of data is less secure.

But in general terms, processes will need to know if items within a frame have been processed or not (i.e. whether processing should be started against them or not).  Also in general terms, items within a frame may be processed more than once by different nodes - e.g. the original frame may be used by resize, and then later by jppeg encode.

But in the same thought process, modified data must become something new; yet to maintain efficiency, we would prefer not to duplicate.  e.g. the original frame is required for resize before background subtraction, but is later modified by drawing on it (direct modification to avoid copy of data).  This implies removing it from the frame for the period of operation, and re-adding it on completion under a new 'name'.


