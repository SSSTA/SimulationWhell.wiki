# How to install this library
---

## Linux

Do the following tasks:

```
mkdir obj
mkdir lib
cd src
gcc -c simulationwhell.c -o ../obj/simulationwhell.o
gcc -c ulfunc.c -o ../obj/ulfunc.o
cd ../lib
ar cr ../lib/libsw.a ulfunc.o simulationwhell.o
```

Finish!

## OS X

DO:

```
mkdir obj
mkdir lib
cd src
clang -c simulationwhell.c -o ../obj/simulationwhell.o
clang -c ulfunc.c -o ../obj/ulfunc.o
cd ../lib
ar -r ../lib/libsw.a ulfunc.o simulationwhell.o
```

## Windows

### Using msys2
If you are using msys2, you can use clang or gcc in msys2. And the how-to workflow is same with the one  on Linux or OS X.

And the only one thing that you have to attend is about the different between "/" and "\".

### Using Visual Studio
If you want to using vs, you might be stuck in some trouble.

First, you should create an Win32 project in vs. The kind of it is a static library. And add those files into the project.And then you can try to build it.

And if there is a error numbered C4996, you need to add `#define _CRT_SECURE_NO_WARNINGS` or search this on the Internet.

###Using OTHER IDEs
You need an static library project to let the source be built.