# garbage collection/Memory use

the node-opencv mat type does not appear too advertise it's size to nodejs, and as a consequence they are not picked up by the GC (Garbage Collection) mechanisms as priority objects to be released, and do not seem to count towards node's concept of it's memory usage.

The outcome of this is that without manual release of the mat objects, node can easily consume all the RAM available very quickly.

## thoughts

It may be that this should be resolved in node-opencv - in that somehow the mat objects can be modified so that nodejs knows their size.  Any thoughts welcome.

For the moment, we must ensure that all mat objects are released with mat.release().

# Async functions

The very nature of processing video means that operations are generally long and CPU intensive.  To maintain responsiveness of nodejs/Node-Red, we should strive to use true Async functions wherever possible.  What these do is start a C++ thread in the background, and then signal the nodejs main thread when results are ready.  This effectively means that all CPU cores can be used for processing, and the nodejs main loop is not held up for long periods.

# frame timing

The nature of using async functions which take significant periods of time to complete means that with every operation, frame timing jitter is introduced.  For example, if we have a video frame entering the system every 40ms (25fps), but  have operations which take anything from 5ms to 70ms to complete, and where the completion time varies, but the end of a chain of operations, we could have frames coming out in bunches 5ms apart, and gaps between frames of 200ms or more.

If this timing is not smoothed at the delivery point for a 'real time' video output, the visual affect is unpleasant.

For output to a video file, this is not an issue, as long as the required frame rate is known.

# frame order

Async processing generally allows for frames to be delivered out of order.  e.g. it does not matter if a jpeg encode is done in parallel with another jpeg encode, and circumstances may cause the second to complete before the first.

However, certain processes require to process frames in sequence.  e.g. the background subtractor works best of frames are in order, and delivery of video to a live feed or recording should be in order.

So some form of frame order recovery is required.

# Node Red message cloning

If a node-opencv mat object is stored in a node-red message directly, and that message is cloned, the mat object becomes unusable.

## thoughts

does this merit an investigation of what it is about the cloning in NR that causes the mat to become unusable; there may be options to resolve this in node-opencv by adding functionality to ocv:mat?

However, if we manage to truly clone the mat object, this may also be a performance issue for us, as copying a large quantity of data (~1mbyte for 640x480) is not efficient, and when processing video, efficiency is important for success.

