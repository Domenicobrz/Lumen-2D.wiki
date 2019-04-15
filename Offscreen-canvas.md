Lumen-2D is gives you the ability to "draw" on screen as you would normally do with an HTML canvas context
This is possible thanks to the [offscreen canvas interface](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) and the resulting 2D canvas context is passed as the `ctx` parameter inside `./libs/createScene.js`


To enable the offscreen canvas, you need to set `deactivateOffscreenCanvas` from `./libs/Globals.js` to `false`. Keep in mind this can slow down your renders by a factor of 1.7x

Everything you draw inside the canvas will modify the radiance received from the pixels affected by it, the "base color" which essentially doesn't make any change in the radiance received is `rgb(128,128,128)`

Here's an example:

If you draw a white square with the offscreen canvas at the center of the screen, with a color value of `rgb(240,240,240)` every pixel in that area will receive a greater amount of radiance compared to the others.

Conversely, drawing a dark square (assume `rgb(40,40,40)`) will decrease the radiance received by the pixels inside that square. The base color `rgb(128,128,128)` makes no change at all in the rendering output

You can increase / decrease the strenght of the effect by changing `offscreenCanvasCPow` in `./libs/Globals.js`

Here's an example on how you'd draw an arc with the offscreen canvas API in your `./libs/createScene.js` file

```javascript
...

function  createScene(scene,  workerData,  motionBlurT,  ctx,  frameNumber)  {
    ...
    
    ctx.strokeStyle = "#444";
    ctx.lineWidth = 0.5;
    ctx.beginPath();
    ctx.arc(0, 0, 3.5, 0, Math.PI*2);
    ctx.stroke();
    
    ...
}

...
```
The main difference between the usual canvas API is that the coordinate system is changed to reflect the virtual scene's coordinate system. So a coordinate of `(0, 0)` is not the top-left pixel in the screen, but the central pixel
The coordinates are also scaled properly to fit in the virtual scene, meaning as an example that the top-center pixel would be at coordinates `(0, Globals.WORLD_SIZE)`
This also means that setting `lineWidth` to 1, doesn't imply that your line will be 1 pixel wide since the "1" is interpreted in world coordinates and might be much bigger or much smaller than 1 pixel