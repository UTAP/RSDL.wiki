<details>
<summary>Table of Contents</summary>

* [`Point`](#point)
    * [`Point`](#point)
* [`Rectangle`](#rectangle)
    * [`Rectangle`](#rectangle)
* [`RGB`](#rgb)
    * [`RGB`](#rgb)
* [`Window`](#window)
    * [`draw_img`](#draw_img)
    * [`show_text`](#show_text)
    * [`draw_point`](#draw_point)
    * [`draw_line`](#draw_line)
    * [`draw_rect`](#draw_rect)
    * [`fill_rect`](#fill_rect)
    * [`fill_circle`](#fill_circle)
    * [`update_screen`](#update_screen)
    * [`clear`](#clear)
    * [`poll_for_event`](#poll_for_event)
* [`Event`](#event)
    * [`get_type`](#get_type)
    * [`get_mouse_position`](#get_mouse_position)
    * [`get_pressed_key`](#get_pressed_key)
* [Miscellaneous](#miscellaneous)
    * [`delay`](#delay)
</details>

---

## `Point`
A struct to store points and coordinates

#### `Point`  
```cpp
Point(int x, int y);
```
Create a Point object. Please note that the y coordinate has a different behaviour in the computer world, than in the math world. The y coordinates grows downwards in computer graphics; Meaning that if a point has a higher y, it will be drawn lower in the screen.

Example:
```cpp
Point P(10, 20);
```
## `Rectangle`
A struct representing a rectangle, mainly used to specify where images must be drawn.

### `Rectangle`
```cpp
Rectangle(int x, int y, int w, int h)
```
Constructs a rectangle with (x,y) as its top-left corner, w as its width, and h as its height.

```cpp
Rectangle(Point top_left, int w, int h)
```
Constructs a rectangle with `top_left` as its top-left corner, w as its width, and h as its height. handy in case you already have a Point representing the top-left of the rectangle.

```cpp
Rectangle(Point top_left, Point bottom_right)
```
Pretty self-explanatory! handy if you already have the two Points and don't want to unpack them.

## `RGB`
A struct to store colors in Red-Green-Blue format

#### `RGB`  
```cpp
RGB(int r, int g, int b)
```
Create an RGB object.

Example:
```cpp
RGB PERSIAN_BLUE(28, 57, 187);
```

## `Window`

#### `draw_img`  
```cpp
draw_img(string filename, Rectangle dst = NULL_RECT, Rectangle src = NULL_RECT, double angle = 0, bool flip_horizontal = false, bool flip_vertical = false);
```
Draws an image with the specified properties. `dst` specifies the part of the window on which the image will be drawn. `src` specifies the part of the image that you want cropped-out and drawn. If any of these Rectangle are the NULL_RECT, then the entire window/image will be selected. So if `dst` is NULL_RECT, then the image will be drawn over the entire window, and if `src` is NULL_RECT, then all of the image is selected (nothing is cropped out). `angle` is how much the picture must be rotated clockwise. The unit of measurement is degrees.
`flip_horizontal` and `flip_vertical` indicate whether the image must be flipped horizontally or vertically, as their name suggests.

Example:
```cpp
win.draw_bmp("myimage.bmp", Rectangle(0,0,200,200));
```
This will draw "my_image.bmp", on the top-left of the window in a rectangle of 200 width and height.

#### `show_text`  
```cpp
show_text(string input, Point src, RGB color = WHITE, string fontAddress = "FreeSans.ttf", int size = 24);
```
Shows the _input_ string starting from `src` with specified color, font and size.

Example:
```cpp
win.show_text("Hello", Point(100, 100), RED, "FreeSans.ttf", 14);
```

#### `draw_point`  
```cpp
draw_point(Point p, RGB color = WHITE);
```
Draws a point with specified color.

Example:
```cpp
win.draw_point(Point(100, 100), BLUE);
```

#### `draw_line`  
```cpp
draw_line(Point src, Point dst, RGB color = WHITE);
```
Draws a line from point `src` to point `dst` with specified color.

Example:
```cpp
win.draw_line(Point(0, 0), Point(100, 100), RED);
```

#### `draw_rect`  
```cpp
draw_rect(Point src, Point size, RGB color = WHITE, unsigned int line_width = 4);
```
Draws a rectangle with specified line_width and color. Top-left corner of rectangle will be at `src`, so bottom-right corner of it will be at `src + size`.

Example:
```cpp
win.draw_rect(Point(100, 100), Point(50, 100), BLUE);
```

#### `fill_rect`  
```cpp
fill_rect(Point src, Point size, RGB color = WHITE);
```
Draws a filled rectangle with specified color. Top-left corner of rectangle will be at `src`, so bottom-right corner of it will be at `src + size`.

Example:
```cpp
win.fill_rect(Point(100, 100), Point(50, 100), BLUE);
```

#### `fill_circle`  
```cpp
fill_circle(Point center, int radius, RGB color);
```
Draws a filled circle with specified color, center and radius.

Example:
```cpp
win.fill_circle(Point(100, 100), 10, BLUE);
```

#### `update_screen`  
```cpp
update_screen();
```
Updates the window to the drawings. Call this method after all of your calls to draw or fill methods to update the screen.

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

#### `poll_for_event`  
```cpp
poll_for_event();
```
Returns the last event happened in window.

Example:
```cpp
Event event = win.poll_for_event();
```

## `Event`
Event objects are returned by window _poll_for_event_ method  
You can get event data or event type from event.

#### `get_type`  
```cpp
get_type();
```
Returns type of event.  
It can be one the following types:  
* `NA`: Returned when no event has been happened in window.
* `LCLICK`: Returned when mouse left button clicked.
* `RCLICK`: Returned when mouse right button clicked.
* `LRELEASE`: Returned when mouse left button released.
* `RRELEASE`: Returned when mouse right button released.
* `MMOTION`: Returned when mouse cursor moved.
* `KEY_PRESS`: Returned when a keyboard key pressed.
* `QUIT`: Returned when a quit from program command was issued.

#### `get_mouse_position`  
```cpp
get_mouse_position();
```
Returns the recent mouse vertical location in window.  
Returns relative valuse if event is a mouse motion.  
Returns `-1` if event is a keyboard key press.

Example:
```cpp
int mouse_y_location;
if(event.get_type() == Event::LCLICK )
   Point p = event.get_mouse_position();
```

#### `get_pressed_key`  
```cpp
get_pressed_key();
```
Returns the character of pressed keyboard key.  
Returns `-1` if event is not a keyboard key press.

Example:
```cpp
char pressedChar;
if(event.get_type() == Event::KEY_PRESS )
   pressedChar = event.get_pressed_key();
```

## Miscellaneous

#### `delay`
```cpp
delay(int millisecond);
```
Delays for given time in millisecond.

Example:
```cpp
delay(40);  // equals 25fps
```
