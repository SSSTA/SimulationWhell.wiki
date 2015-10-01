#Install SimulationWhell on Your Computer

It isn't necessary to install this library on your computer.But if you want to do that, the following is about how to install it.

##Unix-Like System

If your computer's operating system is a unix-like system, such as Linux, FreeBSD , OS X, installing might be easy.

THE FIRST STEP is making sure that you have compiled this library, and you got a file whose name might be `libsw.a`. 

The second step is to copy libsw.a (the static library) to the path which might be /usr/lib . And make sure that the compile (GCC,clang,and so on) can find it.

The step 3 is copy the files in the folder, named "include", to the path which might be /usr/include .

The step of final is to use it.

## Windows

You actually can not install this library on your MS-Windows, because there you can not.
But the following will tell you how to use this library on your IDEs. Before that, there is another thing that you can do what can be done on the unix-like system on the MS-Windows.

### Visual Studio 

There are two step to make this library can be used on Visual Studio.

The first step is add the path of your static library to your project's preference.
```
* 项目 -> 属性 -> VC++目录 -> 库目录 => Add the path of static library to it
* 项目 -> 属性 -> 链接器 -> 附加依赖项 => Add the file's name of static library to it
```

The second step is to add the path of include to your project's preference.
```
* 项目 -> 属性 -> VC++目录 -> 包含目录 => Add the path of "include" to it
```
And then you can use it as you wish.

### Code::Blocks and other IDEs

You might need to Google how to do this :)


TODO