Welcome to the PySceneDetect feature tracker, used for development specific book-keeping and idea management.  In this context, features include application features, enhancements, bugfixes, and any other changes to the codebase or PySceneDetect project in general.

Note that development of v0.5 is underway, which includes major changes to the PySceneDetect API.  From that release forwards, however, the API should be considered stable, and backwards compatibility will be considered at that point for all major changes.  For a sample of the new API, see the [v0.5 test script](https://github.com/Breakthrough/PySceneDetect/blob/master/api_test.py), which just showcases some of the basic usage and features (used mainly for development purposes).

------------------------------------------------

## Under Development & Consideration

### Under Development for Next Release (v0.5)

| Type | Description | Complete | Issue |
| :---         | :--- |    :---:      |          :---: |
| major | major changes to API, in an effort to make it relatively stable from this point forwards, by making it much more user-friendly and extensible, re-implementing much of PySceneDetect as such |  N     | N/A    |
| feature | export scenes in HTML format - create and use a built-in template by default, or allow the user to create one (note, will require selecting a particular HTML templating engine) |  N     | [#17](https://github.com/Breakthrough/PySceneDetect/issues/17)    |
| bugfix | fix input video seeking and duration/end time setting when combined with export flag    |   N  | N/A     |


------------------------------------------------

### Planned for Subsequent Release (v0.5.1)

| Type | Description | Complete | Issue |
| :---         | :--- |    :---:      |          :---: |
| enhancement | multithreaded implementation of detection algorithms for improved performance |  N     | N/A    |

------------------------------------------------

### Under Consideration for Future Minor/Major Release (v0.5.2 / v0.6)

| Type | Description | Complete | Issue |
| :---         | :--- |    :---:      |          :---: |
| feature | output either Bash or batch script (maybe use Python script instead) containing `ffmpeg` calls for each scene |  N     | N/A    |
| enhancement | improve robustness of content-aware detection by combining with edge detection (similar to MATLAB-based scene change detector) |  N     | N/A    |
| feature | automatic threshold detection for the current scene detection methods (can be done in pre-pass if necessary) |  N     | N/A    |
