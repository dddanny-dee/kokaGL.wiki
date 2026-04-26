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