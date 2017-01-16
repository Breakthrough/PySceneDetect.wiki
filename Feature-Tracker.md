Welcome to the DVR-Scan wiki, used for development specific book-keeping and idea management.

------------------------------------------------

## Features Under Development & Consideration

### Features Under Development for Upcoming v0.4.1 Release

 - export scenes in HTML format
 - fix input video seeking and duration/end time setting when combined with export flag


### Tasks & Features for Subsequent v0.4.2 Release

 - multithreaded implementation of detection algorithms for improved performance

### Ideas Under Consideration Moving Forwards

 - output either Bash or batch script (maybe use Python script instead) containing ffmpeg calls for each scene?
 - improve robustness of content-aware detection by combining with edge detection (similar to MATLAB-based scene change detector)
 - automatic threshold detection for the current scene detection methods (can be done in pre-pass if necessary)
