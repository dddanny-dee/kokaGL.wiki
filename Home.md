Welcome to the KokaGL Wiki!

# Background 

KokaGL is not my first graphics project, but it is my first hardware accelerated renderer. It also happens to be the biggest C++ project I have attempted thus far- Progress is very slow because the mental overhead of juggling build systems, external dependencies, and the entire OpenGL API in my mind is very difficult. Nevertheless, we keep moving forward.

# Goals
KokaGL is going to have most of the staples of a renderer. A parser, inputs, and a materials pipeline; These are new systems to me, but they build up towards me toying around with a couple novel render pipeline ideas I have- those being:

## FFTAA
* A future-frame temporal anti-aliasing implementation (FFTAA). Let N be the number of frames drawn; At any given moment, N is buffered while N-1 along with a motion vector is sent to a TAA algorithm to represent the current display image. The TAA algorithm can access N in a buffer that perfectly represents the pixels in the future. I believe this will produce an excellent visual quality output at the cost of an extra frame of latency however, this chains nicely into...

## ASW
* An implementation of Oculus Asynchronous Screen Warp for 2D screens. This is a system that re-projects the current frame buffer in accordance with the most recent camera inputs. If implemented well, it perceptually makes a low frame rate feel like a higher one by making camera movement fluid even when the GPU has not produced a new frame. 
Current implementation of this method suffer from a simple issue: When a frame is re-projected, there is no information to fill-in where the camera is looking at near the edges.

## Tradeoffs
I believe that these two techniques combined can compliment each other. Because FFTAA adds another frame of latency, ASW can bite back some of the perceived mouse input latency. Where ASW doesn't have information near the edge to fill in on re-projection, FFTAA conveniently carries one frame of information from the future- They seem like mutually beneficial systems.

However, there are a few downside to this pipeline:
* Latency- you will simply have more of it; Inherent to the fact that a frame is being buffered. In practice, this means that you must target higher frame rates. Since I have set a decent latency threshold of 50 ms, you must target 40fps as the floor to use FFTAA since it is double buffered.
* Actors and animations in the world will always be a frame behind, however, client-server based physics engines such as Valve's Source Engine already do this. And if a physics engine were implemented into kokaGL, honestly everything would be temporally lined up.
* The overhead is still unknown as I have not gotten to the implementation stage yet. It is possible that the computational needed for such a pipeline might outweigh the perpetual smoothness and sharpness gained.

I can go on and on about hard latency floors, but the only way I can tell if this idea can work is how it __feels__ in game- how bad a muzzle flash from <= 50ms feels, for example. I genuinely believe I have something special cooking here.