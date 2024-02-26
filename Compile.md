## Compile a code that uses class-OpenGL

Using class-OpenGL in a C++ code is quite simple. The simplest code is an empty window:

```
g++ empty-window.cc class-OpenGL.cc -o empty-window -framework OpenGL -framework GLUT -Wno-deprecated -DGL_SILENCE_DEPRECATION -lpng  -std=c++11
```

where empty-window.cc contains

### empty-window.cc using class-OpenGL
```cpp
#include "class-OpenGL.h"

int main(int argc, char** argv)
{
 OpenGL_Display::CallOpenGLMainFunctions(argc,argv);
 return 0;
}
```
