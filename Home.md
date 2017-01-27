
Supports mingw gcc, msvc(>=2013) for desktop and store, android, ios, maemo5, maemo6(meego), sailfish os etc. Just run

    export FFSRC=/path/to/ffmpeg # if no ffmpeg source fold under this dir
    ./build_ffmpeg.sh            # build for host platform

You can pass an arguments to the script, `./build_ffmpeg.sh TARGET_OS TARGET_ARCH`.

For example

    ./build_ffmpeg.sh android        # android armv7
    ./build_ffmpeg.sh android x86    # android x86
    ./build_ffmpeg.sh ios arm64

You may have to set some vars in `config-${TARGET_OS}.sh`.

For example build for android, you have to set

    NDK_ROOT=your/ndk/dir

in config-android.sh.

After building, the result headers and libs you need are in `sdk-${TARGET_OS}-${TARGET_ARCH}`


## MinGW Cross Build

Install mingw-w64 compiler on linux or macOS, run `./build_ffmpeg.sh mingw64 i686` or `./build_ffmpeg.sh mingw64 x86_64`

## Build with VC 2013 for Windows Desktop

Open vs prompt, go to msys' bin dir and run

    sh --login -i

Then your are ready to use bash environment and with VC environment. Then go to ffmpeg source dir and run './build_ffmpeg.sh vc'

if get error about gawk, just ignore `make -ki`

ref: http://ffmpeg.org/platform.html#Microsoft-Visual-C_002b_002b-or-Intel-C_002b_002b-Compiler-for-Windows


## Windows Store

MSYS2 is required. Modify `MSYS2_BIN` in msys2.bat in this project dir. Goto winstore dir, click a shortcut. Follow the guide in the new shell window.

##### ARM ASM

You need gas-preprocessor.pl and cpp.exe from gcc toolchain to build asm code. Otherwise asm code will be disabled.


## Android

Modify `NDK_ROOT=your/ndk/dir` in config-android.sh, and run `./build_ffmpeg.sh android`. gcc 4.9 is required.

#### clang

Run `android_toolchain=clang ./build_ffmpeg.sh android`

## iOS

To build for 1 architecture, run

    export FFSRC=/path/to/ffmpeg # if no ffmpeg source fold under this dir
    ./build_ffmpeg.sh ios armv7 # or arm64, i386 etc

The result libraries are in sdk-ios-armv7.

To build s universal library supports all architectures (default are armv7, arm64, i386, x86_64), run

    export FFSRC=/path/to/ffmpeg # if no ffmpeg source fold under this dir
    ./ios.sh

The result libraries are in sdk-ios

**Bitcode** is enabled for devices by default. To disable bitcode, run `BITCODE=0 ./build_ffmpeg.sh ...` or `BITCODE=0 ./ios.sh` instead

Use `IOS_VERSION` to control mininal target version: `IOS_VERSION=5.0 ./build_ffmpeg.sh ios armv7`

To build iOS 5.0 or older version with the latest SDK, you may need to copy `crt1.3.1.o` and `crt1.o` to iOS sdk `/usr/lib` dir.


## Raspberry Pi

#### Host Build

./build_ffmpeg.sh rpi

#### Cross Build

Download toolchains and sysroot

- http://gnutoolchains.com/raspberry/ (windows, sysroot included)
- http://www.jaredwolff.com/toolchains/ (macOS)
- https://developer.arm.com/open-source/gnu-toolchain/gnu-rm
- https://launchpad.net/gcc-arm-embedded
- https://github.com/raspberrypi/tools/tree/master/arm-bcm2708 (linux)

The default gcc is arm-linux-gnueabihf-gcc, sysroot is gcc sysroot. Set `PATH` to include gcc dir `export PATH=$GCC_BIN_DIR:$PATH`. Run `./build_ffmpeg.sh rpi` or `CROSS_PREFIX=your_prefix SYSROOT=your_sysroot ./build_ffmpeg.sh rpi`.


## Prebuilt FFmpeg

- [QtAV sourceforge (windows, linux, android)](https://sourceforge.net/projects/qtav/files/depends/FFmpeg)


## TODO

- simplify vc build for desktop like winstore