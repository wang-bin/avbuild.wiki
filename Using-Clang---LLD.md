## Cross Build with VC+Win SDK
- rc/winres used in chromium for all platforms: https://github.com/nico/hack/tree/master/res
- set env var NM=llvm-nm AR=llvm-ar, they are used by makedef

## Problems using lld
- does not support apple weak linking, can not recognize weak symbols in objects, lack of option -weak_framework, -weak-l etc.