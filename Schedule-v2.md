Updated Tasks

Greg
* Respond to code reviews
* Test angle tracking with Oculus
* Install linux + set up Oculus
* Help Aakash with cuda
* Think of more things to do 

Aakash
* Research the best way for decoding and processing video files. It's probably on the GPU. Create a short list of our options, and the pros and cons of each. If it doesn't look like you're finding anything good and feasible in 2 hours, let me know what you've found, and then we should probably email Kayvon and continue searching.

If you do find something, see if you can get it working, and if it's better.

This looks like a good start: http://docs.nvidia.com/cuda/video-decoder/#axzz3YkFwBsMv

Actually, it looks like exactly what we want. Still look into some other stuff for a little bit. 

"Applications can decode video streams on the GPU into Video Memory, and also *apply a post processing stage on the uncompressed video surfaces with CUDA*. CUDA supports I/O transfers of video surfaces to system memory using CUDA’s fast asynchronous uploads and read-backs. For display, *CUDA supports native graphics interoperability, enabling the application to render the video generated surfaces using a 3D API such as OpenGL (Windows and Linux)*..."

Note: if our video isn't in a format supported by this, simply use a tool like Handbrake to transcode it to one that is. Also, H.264 is apparently the best? So use that? It'd be cool to include in our final presentation how we chose the best video codec