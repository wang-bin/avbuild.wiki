
Supports mingw gcc, msvc(2013), android, ios, maemo5, maemo6(meego), sailfish os etc. Just put the script in ffmpeg source tree and run

    ./build_ffmpeg.sh

You can pass an arguments to the script, `./build_ffmpeg.sh TARGET_OS TARGET_ARCH`.

For example

    ./build_ffmpeg.sh android        # android armv7
    ./build_ffmpeg.sh android x86    # android x86
    ./build_ffmpeg.sh ios
    ./build_ffmpeg.sh ios_simulator  # ios x86

You may have to set some vars in `config-${TARGET_OS}.sh`.

For example build for android, you have to set

    NDK_ROOT=your/ndk/dir

in config-android.sh.

After building, the result headers and libs you need are in `sdk-${TARGET_OS}-${TARGET_ARCH}`


## Build with VC 2013 for Windows Desktop

Open vs prompt, go to msys' bin dir and run

    sh --login -i

Then your are ready to use bash environment and with VC environment. Then go to ffmpeg source dir and run './build_ffmpeg.sh vc'

if get error about gawk, just ignore `make -ki`

ref: http://ffmpeg.org/platform.html#Microsoft-Visual-C_002b_002b-or-Intel-C_002b_002b-Compiler-for-Windows


## Additional Tools Required for Windows Desktop

Your msys may lack of some command line tools that ffmpeg build system needs, such as pr, od, install, pkg-config, nasm. You can download one of build-ffmpeg-win-additinal-tools_msys2/gnuwin32.7z here: https://sourceforge.net/projects/qtav/files/depends/

extract and append it's bin dir to PATH. then you can build ffmpeg with gcc or vc.

If you build with vc and not vs2013, you have to download [c99wrap](https://github.com/libav/c99-to-c89/)


## Windows Store

MSYS2 is required. Modify msys2.bat in this project dir. Goto winstore dir, click a shortcut and a visual studio prompt window is shown. Run `call winstore.bat`. In the new shell window, goto this project dir

    export FFSRC=/path/to/ffmpeg
    ./build_ffmpeg.sh


## Prebuilt FFmpeg

- [QtAV sourceforge (windows, linux, android](https://sourceforge.net/projects/qtav/files/depends/FFmpeg)

## TODO

- android multi archs
- iOS multi archs
