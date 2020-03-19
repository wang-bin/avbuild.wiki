Supported host platforms:

- [x] Windows

Requirements:
- MSVC (if build with vc)
- MSYS2
- MSYS2 packages: `pacman -Sy --needed diffutils gawk patch pkg-config mingw-w64-i686-gcc mingw-w64-x86_64-gcc nasm yasm`
- Environment var `MSYS2_DIR` must be set in [tools\msys2.bat](https://github.com/wang-bin/avbuild/blob/master/tools/msys2.bat#L5), for example `C:\msys64`. 

Build Steps:
- Click a shortcut in [tools dir](https://github.com/wang-bin/avbuild/tree/master/tools). Follow the guide in the new shell window.

> You can also start a vs prompt, go to msys' bin dir and run `sh --login -i` and `./avbuild.sh vc` to build for desktop

## TODO
- build in WSL