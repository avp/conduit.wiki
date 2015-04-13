# Environment Setup

The first thing you can do is make sure you have all the CUDA stuff installed correctly on your system.
To do this, just use the `buildtest` runmode.

```sh
git clone git@github.com:avp/conduit
cd conduit
mkdir build
cd build
cmake ../src
make
./conduit buildtest
```

Ensure you have the following also installed on your system:

- CUDA
- OpenCV
- OpenGL
- GLUT
- GLEW
- GLM
- Oculus SDK
- ffmpeg

## Runmodes

```
./conduit buildtest
./conduit playvideo file.mp4
./conduit render
```