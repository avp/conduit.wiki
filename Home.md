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

- CUDA [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads)
- OpenCV (brew install opencv)
- OpenGL
- GLUT
- GLEW (brew install glew)
- GLM (brew install glm)
- SDL2
- Oculus SDK [https://developer.oculus.com/downloads/](https://developer.oculus.com/downloads/)
- ffmpeg

## Runmodes

```
./conduit buildtest
./conduit playvideo file.mp4
./conduit render file.mp4
./conduit cylinderwarp file.mp4
```