This repository is a fork from the official [hsnr-gamera/gamera-4](https://github.com/hsnr-gamera/gamera-4) repository. To quickly fix many issues we had when migrating from Python2 to Python3, we made changes to our fork for it to work with the jobs in [Rodan](https://github.com/ddmal/rodan).

### Fixes for (Non) Interactive Classifier (commit [@3865c74](https://github.com/DDMAL/gamera4-rodan/commit/3865c74f067dddfe46c7d5c73f0b4708bcf3bacb))
The file `include/knnmodule.hpp` expects a `PyObject` type `PyBytes` for `id`. We understand that this is not intended because, in other Python wrapper files of Gamera, there are many checks for `id` to be Unicode and not Bytes. 
More detailed descriptions can be found in [issue #69](https://github.com/hsnr-gamera/gamera-4/issues/69) on the official Gamera-4 Repo. At the time of writing this, the official Gamera-4 has not addressed this issue. 

### MusicStaves Toolkit
The [MusicStaves Toolkit](https://gamera.informatik.hsnr.de/addons/musicstaves/index.html) is one of Gamera's additional packages for document analysis problems that are too specific to be included in the core distribution. 
Rodan specifically uses MusicStaves for [Heuristic Pitch Finding](https://github.com/DDMAL/Rodan/blob/master/rodan-main/code/rodan/jobs/heuristic_pitch_finding/StaffFinding.py), [Miyao Staff Finder and Roach-Tatem Remove Staff Lines](https://github.com/DDMAL/Rodan/tree/master/rodan-main/code/rodan/jobs/gamera_rodan/wrappers/toolkits/music_staves) jobs. 

As of August 2023, there is no official support for Gamera-4 with the MusicStaves toolkit (i.e. MusicStaves is still in Python2). Since then we have made small fixes (mostly integers-floats-bytes type conversion) on [gamera4-rodan/musicstaves](https://github.com/DDMAL/gamera4-rodan/tree/main/musicstaves) in order to keep using the package with Gamera4 in Python3. 

MusicStaves Toolkit is built and installed [here](https://github.com/DDMAL/Rodan/blob/c578706fed0cc7e062306d14db1513f569033de5/python3-celery/Dockerfile#L70C1-L74C1). 
