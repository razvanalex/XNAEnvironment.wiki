# Welcome to the XNAEnviroment wiki!

XNAEnviroment is a project made in C# with XNA framework. It's a game engine developed by me and it includes things like skydome, billboards system, terrain rendering system and more...

## HOW TO USE:
### KEYS:
* W, A, S, D - control the position of camera
* Shift - increase the speed of camera
* Space - change time mode: manual, automatic, real time
* T - turn on/off terrain
* P - screenshot
* F - fullscreen
* B - depth blur
* Up/Down - move the sun/moon across the sky in manual mode
* 1, 2, 3, 4, 5 above QWERTY keyboard - change water's graphics (Very low/Low/Medium/High/Very low)
* 1, 2, 3, 4 from NumPad = change water's properties(Length/speed/height of waves) with specific values
* hold Ctrl - show mouse cursor and lock the camera
* PageUP/PageDown - change the height of terrain
* Q/ESC - close the app
* U/J - change height of models[0]

### Code:
* To add models:
```C#
models.Add(new Models(Content.Load<Model>("MODEL.fbx"), (Vector3)POSITION, (Vector3)ROTATION, (Vector3)SCALE, GraphicsDevice));
```
* To change initial camera:
```C#
camera = new FreeCamera((Vector3)POSITION, (float)YAW, (float)PITCH, (float)NEAR_PLANE, (float)FAR_PLANE, GraphicsDevice);
```
* To change texture tiling:
```C#
//in LoadContent() change the value like that:
terrain.textureTiling[OBJECT] = TILING_VALUE;
//OBJECT = 0-3; TILING_VALUE = any value you want
```

## Screenshots
![Beach](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_10.png)
![Sunrise](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_11.png)
![Lens Flares](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_12.png)
![moon](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_14.png)
![moon rise](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_15.png)
![clouds](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_18.png)
![sunset+clouds](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_17.png)
![moon reflection](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_16.png)
![terrain water gradient](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_23.png)
![billboards](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_35.png)
![light scattering](https://github.com/razvanalex/XNAEnviroment/blob/master/WindowsGame2/WindowsGame2/WindowsGame2/bin/x86/Debug/ScreenShots/ScreenShot_29.png)
