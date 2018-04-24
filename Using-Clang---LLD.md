## Cross Build with VC+Win SDK
- binutils: dumpbin=>llvm-nm, lib=>llvm-ar, windres=>https://github.com/nico/hack/tree/master/res(used in chromium for all platforms) or llvm-rc? https://github.com/mstorsjo/llvm-mingw/blob/master/Dockerfile
- [vcrt](https://sourceforge.net/projects/avbuild/files/dep/msvcrt-dev.7z/download) and [windows sdk](https://sourceforge.net/projects/avbuild/files/dep/winsdk.7z/download) are required
- symbolic links required on case sensitive file systems

## Problems using lld
- does not support apple weak linking, can not recognize weak symbols in objects, lack of option -weak_framework, -weak-l etc.