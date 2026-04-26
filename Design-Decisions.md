This documentation mostly cover quirks and idiosyncrasies that I am developing around.

### Framerate

* KokaGL scenes should be limited to 1000 frames per second mainly because my mouse's polling is 1000 hertz. Looking with the mouse and raw mouse input exhibits strange behavior when the frame rate exceeds the polling rate. I am not interested in defining this behavior, however it does exist if you wish to profile performance in extreme cases. 

* KokaGL will be set to a framerate of 20 when the window is not currently focused. 
This is an energy-saving feature that can be disabled. 
__ Note: A scene going below this frame rate will make the dev UI unresponsive since it is immediately rendered. __

### Latency

* A latency I want to target in KokaGL is no more than 50ms. I personally find latency above this threshold to degrade quick inputs. In practice, this means that scenes should target a 40fps minimum since the double-buffer required to make FFTAA work will stay below a 50 ms latency floor. 
__ Note: If you choose not to use FFTAA, KokaGL scenes should not go below 30fps, as I personally find the motion clarity to be poor below this framerate. __

