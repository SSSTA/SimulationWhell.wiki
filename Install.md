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
