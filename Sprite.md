# Sprite
These are all the methods supported by the Sprite class. Most of the animation-related methods also have an additional _to_ version of the method which can be used when the starting values aren't important.

***

## Constructor
>
```lua
sprite Sprite( string filepath [, Layer layer = Background, Origin origin = TopLeft, int x = 0, int y = 0] )
```
>
###### Required Arguments
* **filepath** - relative path of the image file including any subdirectories
>
###### Optional Arguments
* **layer** - the [Layer](../Layers) on which the sprite should appear
* **origin** - the [Origin](../Origin) of the image
* **x** - x coordinate of the sprite
* **y** - y coordinate of the sprite
>
###### Returns
* **Sprite object** on which you can use the methods that follow


***

# Commands

## Fade
>
Changes the alpha (opacity) of an object. Value must be between **0.0** (fully invisible) and **1.0** (fully visible)
>
```lua
Sprite:fade( float startalpha, float endalpha [, int duration = 0, Easing easing = Linear] )
Sprite:fadeTo( float endalpha [, int duration = 0, Easing easing = Linear] )
```
>
###### Required Arguments
* **startalpha** - alpha value at start
* **endalpha** - alpha value at end
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../Easing) function to use


## Move
>
Move an object across the screen. Coordinates must be integer values (whole numbers). **0, 0** is the top left corner of the screen and **640, 480** is the bottom right corner of the screen.
```lua
>
Sprite:move( int sx, int sy, int tx, int ty [, int duration = 0, Easing easing = Linear] )
Sprite:moveTo( int tx, int ty [, int duration = 0, Easing easing = Linear] )
```
###### Required Arguments
* **sx** - starting x coordinate
* **sy** - starting y coordinate
* **tx** - target x coordinate
* **ty** - target y coordinate
>
###### Optional Arguments
* **duration** - duration of the transition in **ms**
* **easing** - an [Easing](../Easing) function to use