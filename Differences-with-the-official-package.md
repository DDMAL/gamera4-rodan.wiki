This repository is a fork from the official [hsnr-gamera/gamera-4](https://github.com/hsnr-gamera/gamera-4) repository. To quickly fix many issues we had when migrating from Python2 to Python3, we made changes to our fork for it to work with the jobs in [Rodan](https://github.com/ddmal/rodan).

### Fixes for (Non) Interactive Classifier ([@3865c74](https://github.com/DDMAL/gamera4-rodan/commit/3865c74f067dddfe46c7d5c73f0b4708bcf3bacb))
The file `include/knnmodule.hpp` expects a `PyObject` type `PyBytes` for `id`. We understand that this is not intended because, in other Python wrapper files of Gamera, there are many checks for `id` to be Unicode and not Bytes. 
More detailed descriptions can be found in [issue #69](https://github.com/hsnr-gamera/gamera-4/issues/69) on the official Gamera-4 Repo. At the time of writing this, the official Gamera-4 has not addressed this issue. 

### MusicStaves Toolkit
