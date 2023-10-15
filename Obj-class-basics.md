# what is Obj?
the Physics::Obj class is a class that holds all of box2d body functions, and makes it easier for you to use in your games. 

# how to use it

to use Obj, you can create a class that inherits from it, just like we did with Window. 

```cpp
#include "OGF.h"
#include <windows.h>
using namespace ogf;
using namespace Physics;

class game : public Window {
public:

	game(std::string name, int width, int height, Uint32 flags = SHOWN) : Window(name, width, height, flags) {}
	

	void Start() override {

	}

	void Update() override {

	}

};


class player : public Obj {
public:
	player(b2World* world, type* t, double x, double y) : Obj(t, world, x, y) {
		body->SetUserData(this);
	}

	void define() override {
	
	}

	void Update() override {

	}
};

int main(int argc, char* argv[]) {
	game w("test", 800, 446);
	Obj* p = new player(w.world, new type("player.bmp", rect(32, 32)), 60, 60);

	while (w.Run());
	return 0;
}
```

lets break down the code. we create a class called player, that inherits from Obj. we define it, **we set body user data as this**, otherwise it will crash, then we have the spawn and update functions, that do the same thing they do in the Window class. we define an object with 
```Obj* p = new player(type, x, y);```

type is a class used to identify objects that are similar to eachother. it has a bmp file as a first argument, this will be the default sprite of the class objects, you can change it, or set it to an animation if you like. it also takes a dimension argument, that can be either 
``circle(radius)``
``rect(width. height)``
``polygon(points)``

and next thing you know you have an object! you can also use ``w.Spawn()`` to spawn an object, ``w.Emit()`` to throw an object from another, or ``w.Attach()`` to attach an object to another.

there are lots of functions in the Obj class, including setting angle position and dimensions, getting said values, using RayCasts, checking if an object is within the proximity of another, what objects or types your object is colliding with, and many more!