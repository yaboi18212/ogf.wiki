
# what is it?
the Window class is obviously the most important one, because it houses windows, events, and all values associated with them.

# how do to make a window
to make a window in OGF, you have to make a class that inherits from either ``Physics::Window``, aka a window that has physics and a world attached to it, 
or ``No_Physics::Window``, a window that does not.
to make said class, you have to do this.
```cpp
#include "OGF.h"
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

int main(int argc, char* argv[]) {
    game w("name", 800, 446, RESIZABLE);
    while (w.Run());
    return 0;
}
```

as you can see, we made a class called game, we made a game object with the parameters name, width, height, and flag (there are lots of flags, i will go over them in another tutorial), and used a while loop with w.Run() as an argument. we use Start() {}, so that all the code you want to run when the window first gets initialized, will run. We also use Update() so that all the code you want to run when the window updates, will go there.

there are lots of functions/variables to use here, they are all in the README file.