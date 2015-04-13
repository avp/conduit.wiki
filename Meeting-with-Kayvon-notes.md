Demo is navigate it while looking around

Choose the subset and warp it properly

1) Just take all the data and do it
render 2 frames for stereo
rendering is the same

2) Rendered image: 

get the video feed that's 1:1 with the pixels with the oculus

video at 30 FPS that contains all possible views


Not looking at 4k videos at one time

OUTPUT: needs to be about 4K eventually



At any one point in time, only send 180 degrees, super low resolution
only inner 5 degrees at highest resolution
send that, plus whatever else you can foveate on in the roundtrip time to the web

at some point only a factor of 2

Over the local client

INPUT: 4K Panoramic video stream
OUTPUT: a video directly for the Oculus for each eye

Each oculus gets 1 stream. 
Compute the output for each user. 

Then parallelize over multiple users. 

Just doing it for 1 user. 

Stage 2) Try to do that for as many users as possible


---

INPUT: 4K Video

In real time, figure out what pixels to put on the display. Just write a renderer for that.
Next: begin to design an algorithm where it figures out pixels that can be eliminated, sent over wire, and still work.

Phase 1) Get it to work
Phase 2) Cut out 180 degrees
Phase 3) Estimate where you'll look at next, or if you know the video content (like the football), where it'll come


Used to do all of this in graphics in the 1980s
and dumb client would just try to do it previously


Write the renderer from scratch.
Latency vs bandwidth tradeoffs - in the spirit of the course

Peope moving eyes within the headset

No problem with using their starter code - but what'll you do

De-risk the project by writing the renderer ourselves.
Parallel, efficiency, latency. 
