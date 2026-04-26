# Welcome to the kokaGL wiki!

## Info

### Background 

KokaGL is my first hardware accelerated renderer. This is my biggest C++ project and progress is very slow because the mental overhead of juggling build systems, external dependencies, and the entire OpenGL API in my mind is very difficult- especially since I've only really been programming for about 2 years.

### Goals
I have two novel ideas for a new rendering pipeline.

* The first idea is an implementation of Oculus ASW, which is a system that reprojects the current frame according to your most recent viewport inputs while the next one is being drawn.
* The second idea is a future-frame temporal anti-aliasing implementation. It will work by showing the n-1 frame to the screen, with the current frame n being buffered and put into a TAA algorithm so that it would have a perfect prediction of where pixels will go.

I believe that these two techniques could work together to produce excellent motion clarity. While my FFTAA idea conceptually adds an additional frame of latency, the input reprojection might mask it for a good level of quality.


## Design Decisions
This documentation mostly cover quirks and idiosyncrasies that I am developing around.

### Framerate

* KokaGL will be limited to 1000fps because the polling rate of my mouse is 1000hz. At this framerate, it is a 1-to-1 motion and behavior above it is not defined.

* KokaGL will be set to a framerate of 20 when the window is not currently focused. 
This is an energy-saving feature that can be disabled. 
__Note: A scene going below this frame rate will make the dev UI unresponsive, as it is immediately rendered.__

### Latency

* A latency I want  to target in KokaGL is no more than 50ms. I personally find latency added above this to degrade quick inputs. In practice, this means that scenes should target a 40fps minimum.  This is because the double-buffer required to make FFTAA work will stay below a 50 ms latency floor.

* If you choose not to use FFTAA, KokaGL scenes should not go below 30fps, as I personally find the motion clarity to be poor below this framerate.

## Background

### Implementation

- I encountered ownership and lifetime issues- This is the first project where implementing class destructors actually made sense given OpenGL's global state. Many classes in this project are just OpenGL managed objects wrapped up for convenience.

### Platforms

- Porting this project to MacOS was pretty straightforward, I mainly just had to switch to cross-platform available tooling and create another VSCode profile.