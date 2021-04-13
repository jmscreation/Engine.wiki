Before you can compile, you'll need the MinGW GCC 10.2.0 or newer compiler. You can download that here.

# Important Linker Settings:

In order to compile your game, you must link the following libraries in this order:

`engine64-s`        Engine Framework (64bit)

`portaudio64-s`     PortAudio (64bit)

`sfml-graphics-s`   SFML

`sfml-window-s`		  SFML

`sfml-system-s`		  SFML

`sfml-network-s`		SFML

`setupapi`			    Used by PortAudio

`winmm`				      Used by SFML

`opengl32`			    Used by SFML

`gdi32`				      Used by SFML

`freetype`			    Used by SFML

`ws2_32`				    Used by SFML

`comdlg32`			    Used by Engine Framework

For 32bit, replace the first 2 linked libraries with:

`engine-s`        Engine Framework (32bit)

`portaudio-s`     PortAudio (32bit)