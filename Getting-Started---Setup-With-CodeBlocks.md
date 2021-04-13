This is a minimal information page to help get you started with a new game that uses this framework.

_Please note: You do not need to compile the engine in order to use it. There are pre-compiled *.a files that are ready to use. All you need is the Engine *.h files in order to compile your game._

***

Firstly, go ahead and download the Engine _New Game_ Template from the [Engine Template](https://github.com/jmscreation/EngineTemplate).

Then, follow the instructions on how to install the template into your CodeBlocks user defined template directory.

Now if you are unsure as to what compiler you have, I strongly suggest you download the compilers that come with the Engine. Download the 32bit + 64bit compilers [here](https://github.com/brechtsanders/winlibs_mingw/releases/tag/10.2.0-11.0.0-8.0.0-r7).


When setting up the compiler, I suggest copying the default _GNU GCC Compiler_ in the CodeBlocks compiler settings.
In order for the _Code Blocks Project_ to find the compiler that is used for the engine, you _MUST_ name the compiler exactly as follows:

This name is used for the 32bit compiler: `GNU GCC 10.2.0 Compiler`

32bit Toolchain setup:
[Image](https://pasteboard.co/I3rVKto.png)


This name is used for the 64bit compiler: `GNU GCC 10.2.0 64bit Compiler`

64bit Toolchain setup:
[Image](https://pasteboard.co/I3rWqws.png)

***

Create a new CodeBlocks Project, and select _User templates -> New Engine Game_

[Image](https://pasteboard.co/I3rZJzj.png)