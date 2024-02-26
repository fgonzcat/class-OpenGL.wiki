## Compile a code that uses class-OpenGL

Using class-OpenGL in a C++ code is quite simple. The simplest code is an empty window:

```
g++ empty-window.cc class-OpenGL.cc -o empty-window -framework OpenGL -framework GLUT -Wno-deprecated -DGL_SILENCE_DEPRECATION -lpng  -std=c++11
```
