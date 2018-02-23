Welcome to the shaderfy wiki!

## Content

1. Including shaderfy to your project
2. Shaderfy
   1. render(...)
   2. fragmentShaders
3. Shaders
   1. Normal
   2. Pixelation
   3. Convolution Kernel
      1. Edge Detect 1

## 1. Including shaderfy to your project
First, [download shaderfy](https://raw.githubusercontent.com/rdlagemann/shaderfy/master/lib/shaderfy.js).

Include it to your project before your .js code that will make use of the lib.
```html
<body>
 ...
 <script src="path/to/shaderfy.js"></script>
 <script src="js/index.js"></script>
</body>
```  

Now shaderfy is in your global object. You can access it in "index.js" through object named `shaderfy`.

***

## 2. Shaderfy
### 1. `shaderfy.render(shaderName, configObject)`
Parameters:  
`shaderName` is one of the shaders available in `shaderfy.fragmentShaders`
```javascript 
configObject: { 
  canvas,     // your HTML canvas Element
  image,      // the image you want to apply the shader
  fitCanvas,  // optional: default = true
  uniforms: { // optional: passes custom properties to the shader, refer to each shader uniform in the shader section
     uniform1,
     uniformN
  }
}
```

