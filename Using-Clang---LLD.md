## Problems to cross build with VC+Win SDK
- too many windows programs are used (rc/winres for example)
- rc/winres used in chromium for all platforms: https://github.com/nico/hack/tree/master/res

## Problems using lld
- does not support apple weak linking, can not recognize weak symbols in objects, lack of option -weak_framework, -weak-l etc.