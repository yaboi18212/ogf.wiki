
# what is it?
the ogf::Window class is obviously the most important one, because it houses windows, events, and all values associated with them.

# how do to make a window
lets say we want to define a window, with the name "Window class test" of width 800, height 446, and it is not resizable.

this is the code for it:

```cpp
#include "OGF.h"

using namespace ogf;
using namespace No_Physics;

int main(int argc, char* argv[]) {
	// define the window class
	Window w = { "Window class test", 800, 446, false };
	
	// game loop
	while (w.Update()) {

	}
	return 0;
```
the following code creates this window:
![image](https://github.com/yaboi18212/ogf/assets/66243153/4a6c6e3b-f828-4d00-87f7-f2c988aa0891)

lets explain the code step by step.
namespace ogf has all the code for all ogf functions and classes.
then we use namespace No_Physics, as we do not require ``Box2D`` physics in our game.

we define the w object of ``Window`` class.

we add our game loop with the argument ``w.Update()``.
this updates the window and returns if the window is running.

# drawing example
lets say we need a window that has a blue square in it, and the background is purple.

here is the code to do that.

```cpp
#include "OGF.h"

using namespace ogf;
using namespace No_Physics;

int main(int argc, char* argv[]) {
	// define the window class
	Window w = { "Window class test", 800, 446, false };

	// change the window color to PURPLE
	w.color = PURPLE;

	// game loop
	while (w.Update()) {
		// draw the rectangle
		w.Fill_Rect(400 - 32, 223 - 32, 64, 64, BLUE);
	}
	return 0;
}```


as you can see i added a ``w.color`` argument, and set it as PURPLE. 
ogf has lots of colors to chose from.

then i used the ``w.Fill_Rect()`` function. it takes x, y, width, height, and color.

this is what it drew:

![Screenshot 2023-10-11 155539](https://github.com/yaboi18212/ogf/assets/66243153/f733938a-4349-47e9-a9ab-20d9c73c4744)

# other features
you can use other functions like this one to draw other shapes, including polygons, circles, sprites, and by using Draw instead of Fill, you draw an outline.

Window comes with an fps variable, delta time, max fps, set icon, and key events that you can use in your games. 

to use key events, here is what you have to do.

```
#include "OGF.h"

using namespace ogf;
using namespace No_Physics;

int main(int argc, char* argv[]) {
	// define the window class
	Window w = { "Window class test", 800, 446, false };

	// change the window color to PURPLE
	w.color = PURPLE;

	// set a framerate cap
	w.max_FPS = 60;

	// game loop
	while (w.Update()) {
		// draw the rectangle
		if (w.k_space_held) w.Fill_Rect(400 - 32, 223 - 32, 64, 64, BLUE);
	}
	return 0;
    }

as you can see i added a ``w.max_FPS`` and set it to 60. now fps will try not to go over 60, but it can sometimes go to 61, as its not perfect.
now, because i used the ``k_space_held`` the rectangle will only draw while the key ``space`` is ``held``. you can use ``pressed`` or ``released`` too.
these are the very basics you will most likely need when working with ogf.
