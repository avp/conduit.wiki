These are all when things are due; they may be completed earlier.
Unless specified, everything due at 11:59pm

**Fri, Apr 24**
Greg:
- Profile video decoding
- Test only streaming parts in view
- Test ffmpeg, see if it decodes faster

**Sat, Apr 25**

Greg: Test project on GHC machines
- Find at least one machine of each graphics card type as indicated in Asst 2, and document its location, if we can switch to its graphics, and if it can run our code so far
- If we need any software to be installed, contact Gates cluster support immediately

Greg:
- Stream outside fovea region at lower bitrate or resolution (nearest neighbor or bilinear)
- Better way to stream video to OpenGL -- framebuffers


**Sun, Apr 26**

Greg:
- Finish up previous stuff.
- Should have a fully-local implementation that runs well due to better decoding and porting to OpenGL.

Aakash:
- Research how you want to set up video streaming. If you choose a simple method, try getting something simple to work (e.g. for just plain sockets, get client to periodically request a random index out of an array of N = some big number, test by SSHing into 2 different GHC machines). If it's more complicated, just get as much done as you want. There's an exam on Monday

- I'm not sure what's the best way to do this, so I'm asking around. At first, I was thinking just a simple socket setup, but there might be things to do this, so you'll want to research those. You'll want a method which can support another compression method tacked onto it as well, ideally. I've done some light searching for what I had in mind, but feel free to look for more stuff:

https://github.com/sourcey/libsourcey (looks like the best option, supports compression, codecs, etc.)
http://www.anirudhtom.com/2011/03/live-streaming-video-tutorial-for.html
https://www.cs.utexas.edu/~teammco/misc/udp_video/ (apparently the code doesn't fully work but you can use it as inspiration)

- Keep in mind that we'll need full-duplex communication, not just server->client: video, but also client->server: here's where I'm looking


==================== Week 4 (Sun, Apr 26 - Sat, May 2) ====================

**Monday**
Exam

**Tuesday**
Greg:
- Help Aakash with server if needed, work on local implementation and view-optimization
- Schedule meeting with Vivek
- Find more ways to relate this project to 418 -- read over final part of http://15418.courses.cs.cmu.edu/spring2015/article/10
- Design a testing harness?

**Thursday**
Aakash: Finish implementing server-client set up. It can now stream videos.
Greg: help with server-client.

**Friday**
Greg:
- Integrate server-client set up with Oculus code.
- Create testing harness.
- Plan out next week


==================== Week 5 (Sun, May 3 - Sat, May 9) =====================

**Sunday**
Greg:
- read up on foveated rendering
- create testing harness
- Plan out this week

Both: start Advanced view-optimization
1) Extrapolate missing pixels if head turns too fast (see time warp)
2) Predict where the head will be when it receives the packet (should be available via Oculus)
3) Other stuff Carmack said

**Wednesday**
Both: Make it better! Finish everything up!

Write outline of project page for judges


**Fri, May 8th **

11:59pm: Project pages are made available to judges for finalist selection.

==================== Week 6 (Sun, May 10 - Mon, May 11) ====================

Sun May 10th (noon) -- Finalists announced, presentation time sign ups

Mon May 11th -- Parallelism Competition (8:30am-11:30am) / Final Report Due at 11:59pm
