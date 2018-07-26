<details>
<summary>Table of Contents</summary>

* [`Window`](#window)
    * [`draw_bmp`](#draw_bmp)
    * [`draw_png`](#draw_png)
    * [`draw_png`](#draw_png)
    * [`show_text`](#show_text)
    * [`draw_bg`](#draw_bg)
    * [`draw_point`](#draw_point)
    * [`draw_line`](#draw_line)
    * [`draw_rect`](#draw_rect)
    * [`fill_rect`](#fill_rect)
    * [`update_screen`](#update_screen)
    * [`clear`](#clear)
    * [`pollForEvent`](#pollforevent)
* [`RGB`](#rgb)
    * [`RGB`](#rgb)
* [`Event`](#event)
    * [`type`](#type)
    * [`mouseX`](#mousex)
    * [`mouseY`](#mousey)
    * [`pressedKey`](#pressedkey)
</details>

---

## `Window`

#### `draw_bmp`  
```cpp
draw_bmp(string filename, int x, int y, int width, int height);
```
draw_bmp(string filename, int x, int y, int width, int height)
Draws a bmp file with the specified width and height. Top left point of image will be at (x,y).  

Example:
```cpp
win.draw_bmp("myimage.bmp", 100, 100, 150, 150);
```

#### `draw_png`  
```cpp
draw_png(string filename, int x, int y, int width, int height);
```
Draws a png file like `draw_bmp` method.  

Example:
```cpp
win.draw_png("myimage.bmp", 100, 100, 150, 150);
```

#### `draw_png`  
```cpp
draw_png(string filename, int x, int y, int width, int height, int angle);
```
Draws a png file like `draw_png` method with specified angle.  

Example:
```cpp
win.draw_png("myimage.bmp", 100, 100, 150, 150, 45);
```

#### `show_text`  
```cpp
show_text(string input, int x, int y, RGB color, string fontAddress, int size);
```
Shows the _input_ string at (x,y) with specified color, font and size.  

Example:
```cpp
win.show_text("Hello", 100, 100, RED, "FreeSans.ttf", 14);
```

#### `draw_bg`  
```cpp
draw_bg(string input, int x, int y);
```
Draws background with image file form the (x,y) point

Example:
```cpp
win.draw_bg("background.jpg", 100, 100);
```

#### `draw_point`  
```cpp
draw_point(int x, int y, RGB color);
```
Draws a point at (x,y) point with specified color.

Example:
```cpp
win.draw_point(100, 100, BLUE);
```

#### `draw_line`  
```cpp
draw_line(int x1, int y1, int x2, int y2, RGB color);
```
Draws a line from point (x1,y1) to (x2,y2) with specified color.

Example:
```cpp
win.draw_line(0, 0, 100, 100, RED);
```

#### `draw_rect`  
```cpp
draw_rect(int x, int y, int width, int height, RGB color);
```
Draws a rectangle from point (x,y) with specified width, height, color.

Example:
```cpp
win.draw_rect(100, 100, 50, 100, BLUE);
```

#### `fill_rect`  
```cpp
fill_rect(int x, int y, int width, int height, RGB color);
```
Draws a rectangle from point (x,y) with specified width, height filled with color.

Example:
```cpp
win.fill_rect(100, 100, 50, 100, BLUE);
```

#### `update_screen`  
```cpp
update_screen();
```
Updates the window to the drawings.(call this method after all of your calls to draw or fill methods to update the screen) 

Example:
```cpp
win.update_screen();
```

#### `clear`  
```cpp
clear();
```
Clears the entire screen.

Example:
```cpp
win.clear();
```

#### `pollForEvent`  
```cpp
pollForEvent();
```
Returns the last event happened in window

Example:
```cpp
Event event = win.pollForEvent();
```

## `RGB`
Create an object of this class to define new colors

#### `RGB`  
```cpp
RGB(int r, int g, int b)
```
Create an object of RGB.

Example:
```cpp
RGB PERSIAN_BLUE(28, 57, 187);
```

## `Event`
Event objects are returned by window _pollForEvent_ method. You can get event data or event type from event.

#### `type`  
```cpp
type();
```
Returns type of event.  
It can be one the following types:  
* `NA`: Returned when no event has been happened in window.
* `LCLICK`: Returned when mouse left button clicked.
* `RCLICK`: Returned when mouse right button clicked.
* `LRELEASE`: Returned when mouse left button released.
* `RRELEASE`: Returned when mouse right button released.
* `MMOTION`: Returned mouse cursor moved.
* `KEY_PRESS`: Returned a keyboard key pressed.

#### `mouseX`  
```cpp
mouseX();
```
Returns the recent mouse horizontal location in window.  
Returns `-1` if event is a keyboard key press.

Example:
```cpp
int mouse_x_location;
if(event.type() == LCLICK )
   mouse_x_location = event.mouseX();
```

#### `mouseY`  
```cpp
mouseY();
```
Returns the recent mouse vertical location in window.  
Returns `-1` if event is a keyboard key press.

Example:
```cpp
int mouse_y_location;
if(event.type() == MMOTION )
   mouse_y_location = event.mouseX();
```

#### `pressedKey`  
```cpp
pressedKey();
```
Returns the character of pressed keyboard key.  
Returns `-1` if event is not a keyboard key press.

Example:
```cpp
char pressedChar;
if(event.type() == KEY_PRESS )
   pressedChar = event.pressedKey();
```
