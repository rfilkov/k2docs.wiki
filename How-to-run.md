### How to run the demo scenes

1. (Kinect-v2) Download and install Kinect for Windows SDK v2.0. The download link is below.
2. (Kinect-v2) If you want to use Kinect speech recognition, download and install the Speech Platform Runtime, as well as EN-US (and other needed) language packs. The download links are below.
3. (Nuitrack-Deprecated) If you want to work with Nuitrack body tracking SDK, please look at [this tip](https://rfilkov.com/2015/01/25/kinect-v2-tips-tricks-examples/#t41).
4. Import this package into new Unity project.
5. Open ‘File / Build settings’ and switch to ‘PC, Mac & Linux Standalone’. The target platform should be ‘Windows’ and architecture - 'Intel 64-bit'.
6. Make sure that 'Direct3D11' is the first option in the ‘Auto Graphics API for Windows’-list setting, in 'Player Settings / Other Settings / Rendering'.
7. Open and run a demo scene of your choice, from a subfolder of 'K2Examples/KinectDemos'-folder. The short descriptions of all demo scenes are available [here](https://github.com/rfilkov/k2docs/wiki/Demo-scenes).

* Kinect for Windows SDK v2.0 (Windows-only) can be found [here](https://www.microsoft.com/en-us/download/details.aspx?id=44561).
* MS Speech Platform Runtime v11 can be downloaded [here](https://www.microsoft.com/en-us/download/details.aspx?id=27225). Please install both x86 and x64 versions, to be on the safe side.
* Kinect for Windows SDK 2.0 language packs can be downloaded [here](https://www.microsoft.com/en-us/download/details.aspx?id=43662).
