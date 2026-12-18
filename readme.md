# raygui Interactive Controls Demo

This is the source from my [raygui Controls Demo](https://youtu.be/OPkSJqVyP2w). It should *not* be considered a quality reference for using raygui or creating dynamic layouts. It is also does not contain an exemplary or even necessary use of Preprocessor Macros, however I simply could not resist the dark magicks.

[![thumb](./thumb.png)](https://youtu.be/OPkSJqVyP2w)

For convenience a build.bat is included, though if you follow the instructions in my [Raylib with Notepad++ video](https://youtu.be/gj6OXFWYKTA) or simply if you are familiar with gcc it is trivial to build. This command assumes raylib is installed at `C:/raylib/raylib`, gcc is accessible from PATH and that the target is Windows:

>gcc -o flag_demo.exe *.c C:\raylib\raylib\src\raylib.rc.data -s -static -Os -std=c99 -Wall -IC:\raylib\raylib\src -Iexternal -DPLATFORM_DESKTOP -LC:\raylib\raylib\src -lraylib -lopengl32 -lgdi32 -lwinmm

As marked above, raylib is expected to be available at C:\raylib\raylib, and is expected to already be built for the target platform.

## Version Note 

Do note! This version is intended for use with a highly specific version of raygui [v5.0](https://github.com/raysan5/raygui/releases/tag/5.0) which is included in the repo. Using the latest version of raygui may not work with this demo, some changes will be required.
My point is this repo stands as an example only of raygui at that particular moment in time, like all raylib-adjacent samples the API is always changing and so it is difficult to create an example that works indefinitely. This repo is not something I intend to maintain indefinitely so it was bound to break at some point. Using this _exact_ repo and this version of raygui should work and has been tested up to **raylib 6.2**

## Dependencies

[raysan5/raylib](https://github.com/raysan5/raylib)

[raysan5/raygui](https://github.com/raysan5/raygui)

## raygui license

raygui is licensed under an unmodified zlib/libpng license, which is an OSI-certified, BSD-like license that allows static linking with closed source software. Check [LICENSE](LICENSE.md) for further details.