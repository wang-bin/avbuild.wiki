
# for All Platforms

- Set FFmpeg source dir in shell environment before build: `export FFSRC=ffmpeg/source/dir`

- You can pass arguments to the script, `./avbuild.sh $TARGET_OS "$TARGET_ARCHS"`.

You may have to set some vars in `config-${TARGET_OS}.sh`.

After building, the result headers and libs you need are in `sdk-${TARGET_OS}-${TARGET_ARCH}` for single architecture build.

## Host Build

Build on windows, linux, macOS, raspberry pi in bash environment. Target platform is host

`./avbuild.sh`


## Multiarch Build for All Platforms

FFmpeg configure script is slow because only 1 job is running. Multiarch build can simultaneously run configure to reduce configure time. In build command `$ENV_VARS ./avbuild.sh $TARGET_OS[$OS_VERSION] "$TARGET_ARCHS"`, `"$TARGET_ARCHS"` can be a list of target `arch[-compiler]`. For example:

```
./avbuild.sh android "armv7 armv8-clang"
./avbuild.sh mingw "x86 x86_64"
./avbuild.sh rpi "armv6-clang-5.0 armv7 armv8"
./avbuild.sh ios "arm64 x86_64"
./avbuild.sh macos10.13
```

The result directory structure is
```
sdk-$TARGET_ARCHS-$COMPILER1
                           /arch11
                           /arch12
sdk-$TARGET_ARCHS-$COMPILER2
                           /arch21
                           /arch22
```

## Lite Build

Copy config-lite.sh to config.sh. Only frequently used features are enabled. Encoding is disabled except hardware accelerated encoders.

# Prebuilt FFmpeg

- [avbuild on sourceforge for all platforms](https://sourceforge.net/projects/avbuild/files)
- [QtAV sourceforge (windows, linux, android)](https://sourceforge.net/projects/qtav/files/depends/FFmpeg)
- [Github Action](https://github.com/wang-bin/avbuild/actions) artifacts

# Used by
- [QtAV](https://github.com/wang-bin/QtAV)
- [libmdk](https://github.com/wang-bin/mdk-sdk)
- [Gyroflow](https://github.com/gyroflow/gyroflow)