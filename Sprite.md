# Sprite
These are all the methods supported by the Sprite class. Most of the animation-related methods also have an additional _to_ version of the method which can be used when the starting values aren't important.

***

## Constructor
```lua
sprite Sprite( string filepath [, Layer layer = Background, Origin origin = TopLeft, int x = 0, int y = 0] )
```
###### Required Arguments
* **filepath** - relative path of the image file including any subdirectories

###### Optional Arguments
* **layer** - the [Layer](../Layers) on which the sprite should appear
* **origin** - the [Origin](../Origin) of the image
* **x** - x coordinate of the sprite
* **y** - y coordinate of the sprite

###### Returns
* **Sprite object** on which you can use the methods that follow


***

## Fading
```lua
Sprite:fade( float startalpha, float endalpha [, int duration = 0, Easing easing = Linear] )
Sprite:fadeTo( float endalpha [, int duration = 0, Easing easing = Linear] )
```