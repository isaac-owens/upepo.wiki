### Webcam
  #### [MediaDevices.getUserMedia()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
  #### [Blend mode difference](https://www.adobe.com/devnet/archive/html5/articles/javascript-motion-detection.html)

- The basic premise of the blend mode difference technique is that two frames are compared pixel for pixel.  Pixel values are subtracted to always get a positive value.  If the images are identical (aka no movement) then a black picture is produced. If there _is_ movement, the current frame will be slightly different than the previous frame and the subtraction of the pixel values will produce color which means something moved between frames!...
---
### Audio
  #### [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- This API will come in handy for controlling pause, play, and volume of background music
---
### Visual
  #### HTML
  #### Canvas
  #### CSS
---
### Challenges
  - The switching of the instruments seems like it will take a bit of thinking through as far as attaching the right sounds to the right instrument.  
  - Figuring out the diffing algorithms
  - Drawing with canvas since I don't have a lot of experience working with it 