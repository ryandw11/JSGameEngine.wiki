## What are they?
Canvas objects are Rectangles, Circles, Text, Sprites, etc, that appear on the canvas.

## Creating a Rectangle
First the rectangle must be constructed.
```JavaScript
var rect = new Rectangle();
```
Then the properties need to be set! They include the position, size, and color.
```javascript
rect.setPosition(0, 0);
rect.setScale(20, 20);
rect.setColor("red");
```
Note: Gradients are also accepted for the color parameter.  
Finally, the rectangle needs to be added to the render list so it is rendered.
```javascript
GameObjects.addGameObject(rect);
```
Overall it looks like this:
```javascript
var rect = new Rectangle();
rect.setPosition(0, 0);
rect.setScale(20, 20);
rect.setColor("red");
GameObjects.addGameObject(rect);
```
## Ellipses
The ellipses can be defined all in the constructor or using methods like with the rectangle.  
Example:
```Javascript
//                  posX, posY, radiusX, radiusY, color
var ell = new Ellipse(100, 100, 20, 50, "purple");
GameObjects.addGameObject(ell);
```

## Text
Like ellipses text can be defined using the constructor, however the text align is only set using the method #setTextAlign(align);  
Example:
```javascript
//                   text, posX, posY, color, size, font (Font is not shown in this example)
var txt = new GText("Hello", 300, 300, "brown", "100px");
GameObjects.addGameObject(txt);
```