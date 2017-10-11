This page is for open discussion of planned features being implemented, including those directly related to issues on [the Development Feature Tracker page](https://github.com/Breakthrough/PySceneDetect/wiki/Development-Feature-Tracker/), as well as those outside of that scope (e.g. documentation or build/distribution-related).

--------

## Upcoming API Changes

### Tutorial/Examples

The following should be included with the v0.5 release as example programs that use the new PySceneDetect API:
- combine content + thresold detectors
 - make a post-process method accept callbacks on each frame, and pass the function:
    - frame num, frame img/mat, scene num, and metrics

Lastly, there should be an example program that generates the average colours (in terms of hue & saturation, or other RGB if requested) of each scene.  For this particular example, however, a short tutorial should also be included, that goes in depth on how the program was constructed.  This should also include some sample ideas for use - for example, using the average colour of each scene to automatically set the background colour of the thumbnails for each scene.
